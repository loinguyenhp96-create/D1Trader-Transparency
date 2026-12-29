<p align="center">
  <a href="https://d1trader.com"><img src="https://www.d1trader.com/favicon-192.png" width="76" height="76" alt="D1Trader"></a>
</p>

# D1Trader · Minh bạch phương pháp

[Website](https://d1trader.com) · [English](#english) · [Cập nhật](CHANGELOG.md) · [Báo lỗi bảo mật](SECURITY.md) · [Miễn trừ trách nhiệm](DISCLAIMER.md)

D1Trader giúp người giao dịch kiểm tra sàn, lập kế hoạch rủi ro trước khi đặt lệnh và đối chiếu lịch sử tín hiệu. **Kho này chỉ chứa tài liệu minh bạch.** Mã nguồn đầy đủ của D1Trader được giữ riêng.

## Capital Manager

Capital Manager ước tính khối lượng giao dịch theo mức lỗ bạn chấp nhận nếu giá chạm điểm dừng lỗ (SL).

| Bước | Cách tính cơ bản |
| --- | --- |
| Ngân sách rủi ro | Vốn × tỷ lệ rủi ro (%) ÷ 100 |
| Khoảng cách đến SL | Trị tuyệt đối của hiệu giá vào và giá SL, quy đổi sang pip |
| Mức lỗ cho một lot | Khoảng cách theo pip × giá trị mỗi pip của một lot |
| Khối lượng lý thuyết | Ngân sách rủi ro ÷ mức lỗ cho một lot |

Với hợp đồng tính theo bước giá (tick), dùng số tick và giá trị mỗi tick tương ứng. Quy đổi các khoản tiền về cùng loại tiền trước khi chia. Nếu khoảng cách bằng 0 hoặc thiếu giá trị hợp đồng, chưa đủ cơ sở tính khối lượng.

Sàn chỉ nhận một số mức khối lượng nhất định. Sau khi làm tròn theo bước lot, hãy nhân lại số lot với mức lỗ cho một lot. Nếu vượt ngân sách, xem xét mức thấp hơn hoặc bỏ qua lệnh. Spread, phí, trượt giá và khoảng trống giá có thể làm thay đổi mức lỗ thực tế.

## D1 Signals

**Nguồn đối chiếu** · [Mục lục báo cáo trên Telegram](https://t.me/d1trader777/8674)

1. Chọn một tuần và mở bài gốc. Kiểm tra ngày bắt đầu, mã giao dịch và số pip có dấu âm hoặc dương.
2. Khi đủ chi tiết, cộng từng dòng hoặc lấy tổng pip thắng trừ độ lớn tổng pip thua. Nếu có chênh lệch, so sánh số tính lại với số công bố. Tổng theo kỳ dùng số công bố.
3. Mỗi tuần chỉ tính một lần, thuộc kỳ chứa ngày thứ Hai đầu tuần, kể cả khi tuần kéo dài sang tháng sau. Không cộng thêm các báo cáo tổng kết tháng hoặc năm. Tuần thiếu tổng công bố không được tính là hòa vốn.

Số pip do kênh báo cáo không cho biết khối lượng khớp lệnh, chi phí hoặc lợi nhuận thực tế của người giao dịch. Lợi nhuận thực tế chưa được xác minh.

## Broker Check

[Tra cứu sàn](https://www.d1trader.com/vi/brokers) theo tên hoặc tên miền. Xác định pháp nhân trong hợp đồng áp dụng cho quốc gia của bạn. Một thương hiệu có thể có nhiều pháp nhân với quyền cung cấp dịch vụ khác nhau.

Theo liên kết đến sổ đăng ký của cơ quan quản lý. So khớp tên pháp nhân, số giấy phép, tình trạng, phạm vi hoạt động và tên miền nếu có. Kiểm tra cảnh báo giả mạo và ngày cập nhật hồ sơ. Nếu thông tin mâu thuẫn, hãy xác minh trực tiếp với cơ quan quản lý trước khi chuyển tiền. Giấy phép của một pháp nhân không tự động áp dụng cho cả thương hiệu.

## Market Pulse và D1 Signal Check

Market Pulse hiển thị giá tham khảo. Các nguồn có thể gồm Finnhub cho cổ phiếu Mỹ và tài sản số, Twelve Data cho ngoại hối, kim loại và chỉ số, Swissquote cho ngoại hối và kim loại, cùng Gold API cho vàng và bạc.

Kiểm tra thời điểm báo giá. Giá giữa mua và bán có thể khác giá khớp tại sàn. [D1 Signal Check](https://www.d1trader.com/vi/risk-calculator) giúp xem lại rủi ro của lệnh dự kiến. Điểm rủi ro không biểu thị xác suất thắng.

---

## English

[Website](https://d1trader.com) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Disclaimer](DISCLAIMER.md)

D1Trader helps traders check brokers, plan risk before an order and review historical signal reports. **This repository contains transparency documentation only.** The full D1Trader source code remains private.

### Capital Manager

Multiply capital by the chosen risk percentage and divide by 100 to get the risk budget. Convert the absolute distance from entry to stop into pips. Multiply that distance by the cash value of one pip per lot to estimate the loss per lot. **Theoretical lots = risk budget ÷ loss per lot.**

Use matching tick counts and tick values for tick-based contracts. Use one currency throughout. A zero distance or missing contract value prevents a meaningful estimate. Recheck the loss after rounding to the broker’s lot step. Consider a smaller size or skip the trade if rounding exceeds the budget. Spreads, fees, slippage and price gaps can change actual losses.

### Signal history

Open the original weekly post from the [Telegram index](https://t.me/d1trader777/8674). Match the week and instrument. Where details are complete, add the signed pip entries or subtract gross losses from gross wins. Compare any discrepancy with the published figure.

Period totals use each published weekly figure once, assigned to the period containing Monday. Separate monthly and annual summaries are excluded. Missing totals do not count as break-even weeks. Reported pips do not establish actual fills, costs or account returns. Actual profits have not been verified.

### Broker Check

Match the legal entity serving your jurisdiction to your client agreement. Follow the regulator’s register link and check the licence number, current status, permitted activities, listed domains and impersonation warnings. Check the review date. Resolve discrepancies with the regulator before funding an account. A licence held by one entity does not cover every company using the brand.

### Market data and risk checks

Market Pulse may reference Finnhub for US stocks and crypto, Twelve Data for FX, metals and indices, Swissquote for FX and metals, and Gold API for gold and silver. Check timestamps and compare indicative prices with your broker’s bid and ask. D1 Signal Check reviews a planned trade’s risk. Its score does not estimate the probability of winning.
