#!/data/data/com.termux/files/usr/bin/bash
# HUY VIP - INSTALLER v2
# Bền hơn: aria2 tải đa luồng, tự thử lại, cài qua stdin, nhật ký lỗi, wake-lock

R='\033[1;31m'; G='\033[1;32m'; Y='\033[1;33m'
B='\033[1;34m'; C='\033[1;36m'; W='\033[1;37m'; N='\033[0m'

D="$HOME/huy_apk"
LOG="$D/run.log"
UA="Mozilla/5.0 (Linux; Android 10) AppleWebKit/537.36 Chrome/120 Mobile Safari/537.36"
# SHA-256 của key (đã chuyển về chữ thường) - không để key dạng chữ trong file
KEY_HASH="8fdf35022d872f12628afca856f73d4b9ce9e0cc2a391a9fda7ab9b9ba5a6fbf"

export DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none
APT_OPTS=(-y -o Dpkg::Options::=--force-confold -o Dpkg::Options::=--force-confdef)

# ---------- UI ----------
banner() {
  clear
  echo -e "${C}╔══════════════════════════════════════╗"
  echo -e "║${W}         HUY VIP - INSTALLER          ${C}║"
  echo -e "╚══════════════════════════════════════╝${N}"
  echo
}
ok()   { echo -e "${G}[✔]${N} $1"; }
err()  { echo -e "${R}[✘]${N} $1"; }
info() { echo -e "${B}[i]${N} $1"; }
warn() { echo -e "${Y}[!]${N} $1"; }

overall_bar() {
  local cur=$1 tot=$2 label=$3 w=30
  local filled=$(( cur * w / tot ))
  local empty=$(( w - filled ))
  printf "${C}%s${N} [" "$label"
  printf "${G}%*s${N}" "$filled" "" | tr ' ' '█'
  printf "%*s" "$empty" "" | tr ' ' '░'
  printf "] ${W}%d%%${N}\n" $(( cur * 100 / tot ))
}

log()  { printf '%s %s\n' "$(date '+%F %T')" "$*" >> "$LOG" 2>/dev/null; }
have() { command -v "$1" >/dev/null 2>&1; }

cleanup() { termux-wake-unlock 2>/dev/null; printf '\033[?25h'; }
trap cleanup EXIT
trap 'echo; err "Đã dừng bởi người dùng"; exit 130' INT TERM

# ---------- Chạy lệnh có giới hạn thời gian, không đọc bàn phím ----------
safe_run() { local t=$1; shift; timeout "$t" "$@" < /dev/null; }

# install_tool <lệnh kiểm tra> <tên gói> <bắt buộc: 1/0>
install_tool() {
  local cmd=$1 pkgname=$2 must=$3 t
  if have "$cmd"; then ok "$pkgname đã có sẵn"; return 0; fi
  for t in 1 2; do
    info "Đang cài $pkgname (lần $t/2)..."
    if safe_run 300 apt-get install "${APT_OPTS[@]}" "$pkgname" && have "$cmd"; then
      ok "Đã cài $pkgname"; return 0
    fi
    warn "Cài $pkgname lỗi, sửa gói rồi thử lại..."
    safe_run 120 dpkg --configure -a --force-confold >/dev/null 2>&1
    safe_run 90 apt-get update >/dev/null 2>&1
  done
  if [ "$must" = "1" ]; then
    err "Không cài được $pkgname. Chạy 'termux-change-repo' đổi mirror rồi chạy lại."
    exit 1
  fi
  warn "Không cài được $pkgname (không bắt buộc, bỏ qua)"
  return 1
}

# ---------- Lấy link tải trực tiếp từ trang MediaFire ----------
# Kết quả: DLURL (link thật), LASTCODE (mã HTTP). Trả 0 nếu lấy được.
resolve_link() {
  local url=$1 tmp="$D/.page.html" code="" d="" ua t
  local -a A
  DLURL=""; LASTCODE=""
  for t in 1 2; do
    for ua in "" "$UA"; do
      A=(); [ -n "$ua" ] && A=(-A "$ua")
      code=$(curl -sL --connect-timeout 8 --max-time 25 "${A[@]}" -o "$tmp" -w '%{http_code}' "$url" </dev/null)
      d=$(grep -oP 'https://download[^"]+' "$tmp" 2>/dev/null | head -1)
      [ -z "$d" ] && d=$(grep -oP 'data-scrambled-url="\K[^"]+' "$tmp" 2>/dev/null | head -1 | base64 -d 2>/dev/null)
      [ -n "$d" ] && break 2
      case "$code" in 404|410) break 2;; esac
    done
    sleep 1
  done
  rm -f "$tmp"
  LASTCODE=$code
  d=${d//&amp;/&}
  [ -z "$d" ] && return 1
  DLURL=$d
  return 0
}

# ---------- Tải file: aria2 (đa luồng, hiện tiến độ) hoặc wget ----------
download_file() {
  local url=$1 out=$2
  if have aria2c; then
    aria2c --timeout=30 --connect-timeout=10 -x4 -s4 -k1M --file-allocation=none \
      --max-tries=3 --retry-wait=2 --summary-interval=0 --console-log-level=warn \
      --download-result=hide -U "$UA" \
      -d "$(dirname "$out")" -o "$(basename "$out")" "$url" < /dev/null
  else
    wget -q --show-progress --progress=bar:force --timeout=30 --tries=3 \
      -U "$UA" -O "$out" "$url" < /dev/null
  fi
}

# ---------- Kiểm tra file là APK thật ----------
verify_apk() {
  local f=$1 size
  [ -s "$f" ] || return 1
  size=$(stat -c %s "$f" 2>/dev/null || echo 0)
  [ "$size" -gt 100000 ] || return 1
  [ "$(head -c2 "$f" 2>/dev/null)" = "PK" ] || return 1
  if have unzip; then unzip -tq "$f" >/dev/null 2>&1 || return 1; fi
  return 0
}

# ---------- Cài APK: stream qua stdin, lỗi thì copy sang /data/local/tmp ----------
install_apk() {
  local f=$1 base size o
  base=$(basename "$f"); size=$(stat -c %s "$f")
  INST_ERR=""
  if [ "$HAS_ROOT" -eq 1 ]; then
    o=$(timeout 240 su -c "pm install -r -S $size" < "$f" 2>&1)
    if ! grep -q Success <<<"$o"; then
      o=$(timeout 240 su -c "cp '$f' /data/local/tmp/$base && chmod 644 /data/local/tmp/$base && pm install -r /data/local/tmp/$base; rm -f /data/local/tmp/$base" < /dev/null 2>&1)
    fi
    grep -q Success <<<"$o" && return 0
    INST_ERR=$(sed -n 's/.*\[\(.*\)\].*/\1/p' <<<"$o" | tail -1)
    [ -z "$INST_ERR" ] && INST_ERR=$(tail -1 <<<"$o")
    return 1
  fi
  info "Đang mở trình cài đặt, hãy bấm 'Cài đặt'..."
  termux-open "$f" </dev/null 2>/dev/null
  echo -ne "${Y}Cài xong thì bấm Enter để tiếp tục...${N}"
  read -r _
  return 0
}

# ---------- Mở app ----------
launch_app() {
  local p=$1 act=$2
  if [ "$HAS_ROOT" -eq 1 ]; then
    timeout 20 su -c "monkey -p '$p' -c android.intent.category.LAUNCHER 1" </dev/null >/dev/null 2>&1
  elif [ -n "$act" ]; then
    am start -n "$p/$act" </dev/null >/dev/null 2>&1
  else
    return 1
  fi
}

# ---------- Xử lý 1 mục: lấy link -> tải -> kiểm tra -> cài ----------
# Dùng biến toàn cục: NAMES URLS REASON PKG_OF ACT_OF TOTAL
process_item() {
  local i=$1 name="${NAMES[$i]}" f="$D/app$((i+1)).apk" t c got=0 badge size
  local -a cands
  IFS='|' read -ra cands <<< "${URLS[$i]}"

  echo
  overall_bar "$i" "$TOTAL" "Tổng tiến độ"
  echo -e "${W}▶ [$((i+1))/$TOTAL] $name${N}"
  rm -f "$f" "$f.aria2"
  REASON[$i]=""

  for t in 1 2 3; do
    DLURL=""
    info "Lấy link tải (lần $t/3)..."
    for c in "${cands[@]}"; do
      resolve_link "$c" && break
    done
    if [ -z "$DLURL" ]; then
      REASON[$i]="không lấy được link (HTTP ${LASTCODE:-?})"
      warn "${REASON[$i]}"; sleep 2; continue
    fi
    ok "Đã lấy link tải"
    info "Đang tải..."
    if download_file "$DLURL" "$f"; then
      if verify_apk "$f"; then got=1; break; fi
      REASON[$i]="file tải về không phải APK hợp lệ"
    else
      REASON[$i]="tải lỗi (mạng yếu?)"
    fi
    warn "${REASON[$i]} - thử lại ($t/3)"
    rm -f "$f" "$f.aria2"; sleep 2
  done

  if [ $got -ne 1 ]; then
    err "$name: ${REASON[$i]}"
    log "FAIL $name | ${REASON[$i]}"
    rm -f "$f" "$f.aria2"
    return 1
  fi

  size=$(du -h "$f" | cut -f1)
  ok "Tải xong ($size) - APK hợp lệ"

  PKG_OF[$i]=""; ACT_OF[$i]=""
  if have aapt; then
    badge=$(aapt dump badging "$f" 2>/dev/null)
    PKG_OF[$i]=$(printf '%s\n' "$badge" | sed -n "s/^package: name='\([^']*\)'.*/\1/p" | head -1)
    ACT_OF[$i]=$(printf '%s\n' "$badge" | sed -n "s/^launchable-activity: name='\([^']*\)'.*/\1/p" | head -1)
  fi

  info "Đang cài đặt..."
  if install_apk "$f"; then
    ok "Đã cài xong $name"
    log "OK   $name"
    rm -f "$f"
    return 0
  fi
  REASON[$i]="cài lỗi: ${INST_ERR:-không rõ}"
  err "$name: ${REASON[$i]}"
  log "FAIL $name | ${REASON[$i]}"
  rm -f "$f"
  return 1
}

# ===================== CHƯƠNG TRÌNH CHÍNH =====================
main() {
  [ -t 0 ] || exec < /dev/tty
  mkdir -p "$D" || { err "Không tạo được thư mục $D"; exit 1; }

  # ===== KEY SYSTEM (CHẠY ĐẦU TIÊN) =====
  banner
  echo -e "${W}         ◆ HỆ THỐNG XÁC THỰC KEY ◆${N}"
  echo -e "${C}────────────────────────────────────────${N}"
  echo -ne "${Y}🔑 Nhập key: ${N}"
  read -r INPUT
  INPUT=$(printf '%s' "$INPUT" | tr -d '\r' | sed 's/^ *//;s/ *$//')
  INPUT=${INPUT,,}
  echo
  if [ "$(printf '%s' "$INPUT" | sha256sum | cut -d' ' -f1)" != "$KEY_HASH" ]; then
    echo -e "${R}╔══════════════════════════════════════╗"
    echo -e "║   ✘  KEY SAI - TRUY CẬP BỊ TỪ CHỐI   ║"
    echo -e "╚══════════════════════════════════════╝${N}"
    exit 1
  fi
  echo -e "${G}╔══════════════════════════════════════╗"
  echo -e "║    ✔  KEY ĐÚNG - ĐANG KHỞI ĐỘNG...   ║"
  echo -e "╚══════════════════════════════════════╝${N}"
  sleep 1.5

  # ===== MENU CHỌN SỐ TAB ROBLOX =====
  local TAB
  while true; do
    banner
    echo -e "${W}      ◆ BẠN MUỐN CLONE MẤY TAB ROBLOX? ◆${N}"
    echo -e "${C}────────────────────────────────────────${N}"
    echo -e "  ${G}[1]${N} 1 tab"
    echo -e "  ${G}[2]${N} 2 tab"
    echo -e "  ${G}[3]${N} 3 tab"
    echo -e "${C}────────────────────────────────────────${N}"
    echo -ne "${Y}👉 Chọn (1-3): ${N}"
    read -r TAB
    TAB=$(printf '%s' "$TAB" | tr -d '\r ')
    case "$TAB" in 1|2|3) break ;; *) err "Chỉ được nhập 1, 2 hoặc 3!"; sleep 1.5 ;; esac
  done

  # ===== DANH SÁCH LINK (mục có dấu | = link dự phòng, thử lần lượt) =====
  local ANYA="https://www.mediafire.com/file/dot9uq5ktd29x4x/Anya-Clone-Release.apk/file|https://www.mediafire.com/file/ewktwu9btnwuzv3/Anya-Clone-Release.apk/file"
  local NEO="https://www.mediafire.com/file/ft3rve9e7t0gx6x/Roblox.Arceus.X.NEO.2.4.5.apk/file"
  local CLONE1="https://www.mediafire.com/file/9xkchh93aha9h60/ArceusX_QT_CloneVip%2528SameHwi%2529By_Anya_01-2.749.1427.apk_clone.apk/file"
  local CLONE2="https://www.mediafire.com/file/sw4yy1h67jrpjrf/ArceusX_QT_CloneVip%2528SameHwi%2529By_Anya_02-2.749.1427.apk_clone.apk/file"
  local CLONE3="https://www.mediafire.com/file/ua7ou95jj7wp46g/ArceusX_QT_CloneVip%2528SameHwi%2529By_Anya_03-2.749.1427.apk_clone.apk/file"

  NAMES=("Anya-Clone"); URLS=("$ANYA")   # bản gốc luôn tải + cài đầu tiên
  case "$TAB" in
    1) NAMES+=("Arceus-X-NEO");                       URLS+=("$NEO") ;;
    2) NAMES+=("Clone-VIP-01" "Clone-VIP-02");        URLS+=("$CLONE1" "$CLONE2") ;;
    3) NAMES+=("Clone-VIP-01" "Clone-VIP-02" "Clone-VIP-03"); URLS+=("$CLONE1" "$CLONE2" "$CLONE3") ;;
  esac
  TOTAL=${#URLS[@]}

  # ===== KIỂM TRA HỆ THỐNG =====
  banner
  ok "Đã chọn clone $TAB tab ($TOTAL file)"
  echo

  info "Kiểm tra kết nối mạng..."
  if ! curl -s --max-time 10 -o /dev/null https://www.mediafire.com; then
    err "Không có mạng hoặc không vào được MediaFire!"; exit 1
  fi
  ok "Mạng ổn"

  # Chỉ update/cài khi còn thiếu công cụ (nhanh hơn, ít rủi ro hơn)
  local c missing=0
  for c in curl grep aria2c aapt; do have "$c" || missing=1; done
  if [ $missing -eq 1 ]; then
    info "Chuẩn bị công cụ còn thiếu..."
    safe_run 120 dpkg --configure -a --force-confold >/dev/null 2>&1
    safe_run 120 apt-get -f install "${APT_OPTS[@]}" >/dev/null 2>&1
    if safe_run 180 apt-get update >/dev/null 2>&1; then ok "Update xong"; else warn "Update lỗi/chậm (vẫn tiếp tục)"; fi
  fi
  install_tool curl   curl 1
  install_tool grep   grep 1
  install_tool aria2c aria2 0
  have aria2c || install_tool wget wget 0
  have aria2c || have wget || { err "Thiếu cả aria2 lẫn wget, không tải được."; exit 1; }
  install_tool aapt   aapt 0

  # Dung lượng trống
  local free_mb
  free_mb=$(df -Pk "$D" 2>/dev/null | tail -1 | tr -s ' ' | cut -d' ' -f4)
  if [ -n "$free_mb" ]; then
    free_mb=$((free_mb / 1024))
    if [ "$free_mb" -lt 700 ]; then warn "Dung lượng trống chỉ còn ${free_mb}MB, có thể không đủ"; else ok "Dung lượng trống: ${free_mb}MB"; fi
  fi

  # Root
  HAS_ROOT=0
  info "Kiểm tra quyền root..."
  if have su && timeout 15 su -c "id -u" < /dev/null 2>/dev/null | grep -q '^0$'; then
    HAS_ROOT=1; ok "Có root - cài tự động"
  else
    warn "Không có root - sẽ mở trình cài đặt APK để bạn bấm cài"
  fi

  # Danh sách app trước khi cài (để biết app mới)
  if [ $HAS_ROOT -eq 1 ]; then
    timeout 20 su -c 'pm list packages -3' </dev/null 2>/dev/null | sort > "$D/.before"
  fi

  # Giữ máy thức trong lúc tải/cài
  termux-wake-lock 2>/dev/null

  cd "$D" || { err "Không vào được $D"; exit 1; }

  # ===== TẢI & CÀI TỪNG FILE =====
  echo
  echo -e "${C}──────── BẮT ĐẦU TẢI & CÀI APK ────────${N}"
  STAT=(); REASON=(); PKG_OF=(); ACT_OF=()
  local i k
  for ((i=0; i<TOTAL; i++)); do
    if process_item "$i"; then STAT[$i]=OK; else STAT[$i]=FAIL; fi
  done

  # ===== THỬ LẠI MỤC LỖI =====
  local -a failed
  while true; do
    failed=()
    for ((i=0; i<TOTAL; i++)); do [ "${STAT[$i]}" = OK ] || failed+=("$i"); done
    [ ${#failed[@]} -eq 0 ] && break
    echo
    warn "Còn ${#failed[@]} mục lỗi:"
    for i in "${failed[@]}"; do err "${NAMES[$i]}: ${REASON[$i]}"; done
    echo -e "${C}Nhật ký lỗi: $LOG${N}"
    echo -ne "${Y}Bấm R để thử lại các mục lỗi, phím khác để bỏ qua: ${N}"
    read -rsn1 k; echo
    [ "${k,,}" = r ] || break
    for i in "${failed[@]}"; do
      if process_item "$i"; then STAT[$i]=OK; else STAT[$i]=FAIL; fi
    done
  done

  echo
  overall_bar "$TOTAL" "$TOTAL" "Tổng tiến độ"

  # ===== TỰ ĐỘNG MỞ APP =====
  local opened=0
  for ((i=0; i<TOTAL; i++)); do
    [ "${STAT[$i]}" = OK ] && [ -n "${PKG_OF[$i]}" ] || continue
    if [ $opened -eq 0 ]; then
      echo; echo -e "${C}──────── TỰ ĐỘNG MỞ ỨNG DỤNG ────────${N}"
    fi
    opened=1
    info "Đang mở ${NAMES[$i]} (${PKG_OF[$i]})..."
    if launch_app "${PKG_OF[$i]}" "${ACT_OF[$i]}"; then ok "Đã mở"; else warn "Không mở tự động được, hãy mở tay"; fi
    sleep 3
  done

  # ===== KẾT QUẢ =====
  local okc=0
  for ((i=0; i<TOTAL; i++)); do [ "${STAT[$i]}" = OK ] && okc=$((okc+1)); done
  if [ $HAS_ROOT -eq 1 ] && [ -f "$D/.before" ]; then
    timeout 20 su -c 'pm list packages -3' </dev/null 2>/dev/null | sort | comm -13 "$D/.before" - > "$D/installed_new.txt"
    [ -s "$D/installed_new.txt" ] && info "Gói mới vào máy: $(grep -c . "$D/installed_new.txt") (xem $D/installed_new.txt)"
  fi
  echo
  echo -e "${G}╔══════════════════════════════════════╗"
  echo -e "║          ✔  HOÀN TẤT TẤT CẢ         ║"
  echo -e "╚══════════════════════════════════════╝${N}"
  ok "Thành công: $okc/$TOTAL"
  [ $okc -lt $TOTAL ] && err "Thất bại: $((TOTAL-okc))/$TOTAL - chạy lại script để thử lại"
}

# Dòng này PHẢI nằm cuối file: nếu file bị cắt thiếu thì script không chạy gì cả
main "$@"
exit 0