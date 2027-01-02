**Tiếng Việt** | [English](README.en.md)

![Hôm nay chơi gì? 10 trò chơi cho hai người](docs/cover.png)

# Hôm nay chơi gì?

10 trò chơi cho hai người, chạy ngay trên trình duyệt điện thoại. Một người tạo phòng, gửi link qua Zalo hoặc Messenger, người kia bấm vào là chơi. Không cài đặt, không tài khoản, không quảng cáo.

**[Chơi thử →](https://honganhtran.github.io/hom-nay-choi-gi/)** Không có ai chơi cùng lúc này? Chọn "Chơi chung trên máy này" để xem cả 10 trò.

## 10 trò chơi

| Tên trong game | Cách chơi |
| --- | --- |
| **Caro XO** | Nối 5 quân liền nhau trước là thắng. Mức khó: kẹp hai đầu để ăn quân. |
| **Săn số** | Tìm số theo thứ tự, ai nhanh mắt hơn thì thắng. Mức khó: số đổi chỗ sau mỗi lần tìm. |
| **Dò mìn** | Đọc các con số để suy ra chỗ có mìn. Mức Dễ thì né mìn, từ mức Vừa thì thi nhau săn mìn trên bàn luôn giải được bằng suy luận, không cần đoán. |
| **Sudoku** | Hai người cùng giải một bảng, giành nhau từng ô; ô càng khó suy ra càng nhiều điểm. Mức Vừa và Khó có ô bí mật, người kia điền thì mình không thấy số. |
| **Nhớ số** | Nhìn bảng vài giây rồi úp lại, thay nhau mở số theo thứ tự. Mỗi vòng thêm một số, sai đủ 3 lần là thua. Mức Khó tráo hai ô sau khi úp. |
| **Lật hình** | Nhớ vị trí, tìm cặp giống nhau; lật trượt thì mức Vừa được tráo hai thẻ, mức Khó được đẩy cả hàng hoặc cột để làm rối đối thủ. |
| **Đoán mật mã** | Thay phiên phá cùng một mật mã, thấy hết gợi ý của nhau; ba mức khó. |
| **Bộ ba** | Tìm nhanh 3 thẻ mà từng đặc điểm hoặc giống hết, hoặc khác hết; có ba mức khó. |
| **Cờ gánh** | Trò dân gian xứ Quảng: đi vào giữa hai quân đối thủ là cả hai đổi thành màu của mình. |
| **Cờ vua** | Luật quốc tế, có gợi ý ô đi được. |

![Màn hình của 10 trò chơi](docs/games.png)

## Vào chơi trong ba bước

![Trang chủ, phòng chơi và màn luật chơi trước ván](docs/flow.png)

Tạo phòng, chọn trò, đọc luật rồi cả hai cùng bấm **Sẵn sàng**.

## Bài toán và cách giải quyết

| Vấn đề khi hai người chơi qua điện thoại | Cách xử lý |
| --- | --- |
| Không muốn tạo tài khoản hay cài app chỉ để chơi vài ván | Vào phòng bằng link, dữ liệu ván chơi đi trực tiếp giữa hai máy |
| Khóa màn hình hoặc chuyển sang Zalo là rớt mạng | Tự phát hiện mất kết nối, giữ chỗ 90 giây và nối lại đúng ván đang chơi |
| Một người tự ý đổi trò khi ván đang hay | Đổi trò hoặc chơi lại giữa ván phải được người kia đồng ý |
| Chủ phòng thoát là mất phòng | Người còn lại tự thành chủ phòng, mã và link mời giữ nguyên |
| Đoán mật mã mà ai nấy tự giải thì như chơi một mình | Cùng một đề, thay phiên đoán và thấy gợi ý của nhau, nên mỗi lần đoán vừa giúp mình vừa giúp đối thủ |
| Lật hình kiểu cũ nhờ may và phải ngồi chờ | Ở mức Khó, lật trượt được đẩy cả hàng hoặc cột đi một ô, nên cả hai phải liên tục tính lại những gì đang nhớ |
| Bấm nhầm trên bàn cờ caro nhỏ | Chạm một lần để ngắm, chạm lần nữa mới đặt quân |
| Nhớ số mà lộ đáp án trong dữ liệu gửi đi thì hết vui | Úp bảng xong, vị trí các số chỉ còn ở máy chủ phòng, mở ô nào mới gửi ô đó |
| Trò tìm số xếp theo ô thì quá dễ | Rải số tự do trên giấy, to nhỏ và nghiêng khác nhau, không đè lên nhau |
| Nút gợi ý dễ làm ván chơi mất công bằng | Tắt sẵn, và khi bật thì cả hai cùng có |
| Chơi chung một máy dễ lộ bài | Màn che khi chuyền máy cho người kia |

## Kỹ thuật

```mermaid
flowchart LR
  A["Máy chủ phòng<br/>giữ trạng thái và kiểm tra luật"] <-->|"WebRTC: hành động, trạng thái"| B["Máy người chơi thứ hai"]
  A -.->|"đăng ký mã phòng"| S["PeerJS<br/>chỉ giúp hai máy tìm thấy nhau"]
  B -.->|"tìm theo mã phòng"| S
```

- **Không cần máy chủ riêng.** Toàn bộ app là một file `index.html` trên GitHub Pages. Hai máy kết nối bằng WebRTC qua [PeerJS](https://peerjs.com/).
- **Chủ phòng là trọng tài.** Máy khách chỉ gửi hành động. Máy chủ phòng kiểm tra luật rồi gửi lại trạng thái mới, nên hai bên luôn khớp nhau.
- **Che thông tin mật.** Trong Lật hình, máy khách chỉ nhận hình của những thẻ đang ngửa. Lời giải Sudoku và mật mã cũng chỉ nằm trên máy chủ phòng.
- **Cùng một hạt giống ngẫu nhiên.** Bàn chơi được sinh từ một con số chung, nên hai máy tự vẽ ra cùng một bàn mà không phải gửi cả bàn qua mạng.
- **Nối lại không mất ván.** Kiểm tra kết nối định kỳ, mỗi người có mã nhận diện riêng cho phòng, vào lại là nhận trạng thái mới nhất.
- **Đề bài tự sinh ngay trên máy.** Bộ ba kiểm soát số bộ có sẵn trên bàn theo từng mức khó. Với Sudoku, mỗi ván app tự sinh một bảng ngẫu nhiên chỉ có 24 đến 28 số cho sẵn, kiểm tra chỉ có một lời giải và không cần đoán. Độ khó dựa trên kiểu suy luận phải dùng, không chỉ dựa vào số ô cho sẵn.
- **Chuyển quyền chủ phòng.** Khi chủ phòng rời đi hoặc mất kết nối quá lâu, máy còn lại nhận lại đúng mã phòng. Chủ cũ quay lại sẽ tự vào như người chơi thứ hai.
- **Hình vẽ bằng mã.** Quân cờ, bàn chơi và biểu tượng là SVG hoặc CSS; âm thanh tạo bằng Web Audio. Không có file ảnh hay nhạc nào phải tải khi chơi.
- **Dễ tiếp cận.** Dùng được bằng bàn phím, có nhãn cho trình đọc màn hình và tôn trọng cài đặt giảm chuyển động.

**Công nghệ:** HTML, CSS, JavaScript thuần, WebRTC (PeerJS), chess.js, Web Audio, Wake Lock, Web Share.

### Chạy trên máy

```bash
git clone https://github.com/HongAnhTran/hom-nay-choi-gi.git
cd hom-nay-choi-gi
python3 -m http.server 8000
```

Mở `http://localhost:8000`. Không cần cài gói hay build.

### Giới hạn hiện tại

- Chủ phòng thoát giữa ván thì phòng còn nhưng ván đó dừng lại.
- Một số mạng chặn kết nối trực tiếp; khi đó dữ liệu có thể đi qua máy chủ chuyển tiếp của PeerJS, hoặc không kết nối được.
- App dành cho người quen chơi với nhau, chưa chống được người cố tình can thiệp vào mã.

## Bản quyền

© 2026 [HongAnhTran](https://github.com/HongAnhTran). Giữ toàn quyền.

Bạn có thể xem mã nguồn và chơi game thoải mái. Vui lòng xin phép trước khi sao chép, chỉnh sửa, phát hành lại hoặc dùng cho mục đích thương mại. Xem [LICENSE](LICENSE).

Dự án dùng [PeerJS](https://github.com/peers/peerjs) (MIT), [chess.js](https://github.com/jhlywa/chess.js) (BSD 2-Clause) và phông chữ [Be Vietnam Pro](https://fonts.google.com/specimen/Be+Vietnam+Pro) (SIL OFL). Các thành phần này thuộc về tác giả của chúng.
