# Repository

**NOT a Go language project.** Single-file HTML board game notation tools for Go (围棋) and Gomoku (五子棋).

## Structure

- `go.html` - Go notation tool (19/13/9 boards, SGF support, Chinese rules)
- `gobang.html` - Gomoku notation tool (15×15 default, auto win detection)
- Zero dependencies, no build, no tests

## Development

- Open HTML files directly in browser (no server needed)
- All CSS/JS embedded inline in HTML
- Language: Chinese (zh-CN)
- Canvas-based rendering

## Key Implementation Details

- SGF properties: PB, PW, SZ, HA, KM, RE, B, W, AB, AW
- Go: Chinese rules (ko prohibition, no suicide except capturing), handicap stones with proper star points, three game types (分先/让先/让子)
- Gomoku: Auto 5-in-row detection in 4 directions
- Responsive: side-by-side above 760px, stacked below