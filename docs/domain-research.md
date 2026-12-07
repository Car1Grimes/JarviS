# Nghiên cứu nghiệp vụ: Dịch vụ thuê xe tự lái ở Nhật (レンタカー)

> Tài liệu đầu vào cho `docs/requirements.md`. Đây là **thông tin tham khảo**, không phải thiết kế.
> Việc chọn quy tắc nào đưa vào hệ thống là quyết định của owner.
>
> Thu thập: 2026-12-07. Số liệu và quy định thay đổi theo thời gian — kiểm tra lại nguồn khi cần.

---

## 1. Thị trường

- **Các hãng lớn:** Toyota Rent a Car, Nippon Rent-A-Car, Times Car Rental, ORIX, Nissan Rent a Car.
  Trong một khảo sát người dùng của Statista, Toyota đứng đầu về lượt đặt xe.
  Không tìm được số liệu thị phần đáng tin cho năm 2025.
- **Car sharing (カーシェア)** là mô hình riêng, dựa trên hội viên.
  Times Car dẫn đầu với khoảng 55.800 xe và 3,24 triệu hội viên (2025), bỏ xa các hãng khác
  (Nissan e-share mobi ~10.000 xe, Mitsui Carshare ~7.200, Toyota Share ~3.100, ORIX Carshare ~2.300).

## 2. Cách tính giá (ví dụ Toyota)

- Giá chia theo **mốc thời gian cố định: 6 giờ, 12 giờ, 24 giờ, rồi cứ thêm mỗi 24 giờ**,
  cộng **phí quá giờ tính theo từng giờ**.
- Hệ thống tự chọn **cách kết hợp rẻ nhất** cho khách.

Ví dụ hạng C1 (Yaris), giá thường, đã gồm thuế:

| Gói | Giá |
|---|---|
| 6 giờ | 6.160¥ |
| 12 giờ | 6.600¥ |
| 24 giờ | 8.580¥ |
| Mỗi 24 giờ tiếp theo | 7.260¥ |
| Quá giờ | 1.320¥/giờ |

Ví dụ áp dụng (có thể dùng làm test case):

| Thời gian thuê | Cách A | Cách B | Kết quả |
|---|---|---|---|
| 8 giờ | 6 giờ + 2 giờ quá giờ = 8.800¥ | gói 12 giờ = 6.600¥ | **6.600¥** |
| 30 giờ | 24 giờ + 6 giờ quá giờ = 16.500¥ | 2 gói 24 giờ = 15.840¥ | **15.840¥** |

Các yếu tố khác ảnh hưởng đến giá:
- Giá riêng cho Tokyo (23 quận, sân bay Narita…) cao hơn giá thường.
- Giá mùa cao điểm.
- Phí chọn đích danh mẫu xe: 2.200¥ / lần.
- Giảm giá hội viên: 10% (thường), 20% (gold).

## 3. Bảo hiểm và NOC

- **免責補償 (CDW):** mua theo ngày, để miễn phần tiền khách phải tự trả khi xảy ra tai nạn.
  Một trang không chính thức nêu mức phổ biến khoảng 540¥ / ngày — cần kiểm tra giá hiện tại của từng hãng.
- **NOC (ノンオペレーションチャージ):** phí bù cho thời gian xe phải nằm sửa.
  Khách **vẫn phải trả NOC dù đã mua CDW**.
  - Xe tự chạy về được cửa hàng: khoảng **20.000¥**.
  - Xe không chạy về được: khoảng **50.000¥**.
- Một số hãng có **gói phụ để miễn NOC** (ví dụ gói ECO của Nippon — không phải bảo hiểm).
  Gói này **chỉ mua được trước khi nhận xe**.
- Xe bị bẩn hoặc ám mùi (ví dụ hút thuốc trong xe cấm hút) **vẫn bị tính NOC** dù đã mua gói bảo hiểm đầy đủ.

## 4. Phí hủy (ví dụ Nippon Rent-A-Car)

| Thời điểm hủy | Phí |
|---|---|
| Trước ngày nhận xe 7 ngày trở lên | Miễn phí |
| Trước 6 đến 3 ngày | 20% giá cơ bản |
| Trước 2 đến 1 ngày | 30% |
| Ngay ngày nhận xe | 50% |
| Đặt và hủy trong cùng một ngày | Miễn phí |

- **No-show:** quá giờ hẹn **1 tiếng** mà khách không liên lạc → đơn bị coi là **đã hủy**, vẫn tính phí hủy.
- Đặt qua trang trung gian thì áp dụng quy định phí hủy của hãng cho thuê xe.

## 5. Quy trình thuê xe

1. **Đặt xe** (web / điện thoại): chọn hạng xe, thời gian, cửa hàng, tùy chọn
   (ghế trẻ em, thẻ ETC, lốp tuyết…). Nên đặt trước 1–4 tuần.
2. **Nhận xe tại cửa hàng (貸渡):** kiểm tra bằng lái, ký hợp đồng,
   **cùng nhân viên kiểm tra và ghi lại vết xước có sẵn**, nghe hướng dẫn sử dụng xe.
3. **Lái xe.**
4. **Đổ đầy bình trước khi trả (満タン返し)**, giữ lại hóa đơn xăng.
   Một số gói không yêu cầu đổ đầy.
5. **Trả xe:** nhân viên kiểm tra lại tình trạng xe.
6. **Thanh toán phần phát sinh:** quá giờ, xăng, NOC.

Trạng thái đơn có thể rút ra: `reserved → checked_out → returned → settled`,
cùng hai nhánh phụ `cancelled` và `no_show`.

Loại bằng lái quyết định hạng xe được thuê (ví dụ bằng 普通 lái được xe con, xe van, xe tải nhẹ đến 1 tấn).

## 6. Thanh toán

### Thời điểm thanh toán

| Thời điểm | Ghi chú |
|---|---|
| **Trả trước online** khi đặt xe | Trên web của hãng hoặc trang trung gian. Toyota chỉ nhận thẻ tín dụng khi trả trên web |
| **Trả tại cửa hàng** khi nhận xe | Nhiều lựa chọn nhất: thẻ, tiền mặt, thẻ ghi nợ |
| **Trả nốt khi trả xe** | Phát sinh: quá giờ, xăng nếu không đổ đầy, NOC |
| **Car sharing** (Times Car) | Trừ thẻ lúc đặt xe và lúc trả xe (thông báo năm 2016, có thể đã thay đổi) |

### Phương thức

| Phương thức | Điều kiện |
|---|---|
| **Thẻ tín dụng** | Phương thức chính (Visa, Master, JCB…). **Bắt buộc với hạng xe cao cấp** (Toyota: C3–C5, SUV3–4, premium; Nippon: xe sang, xe tải, xe buýt nhỏ). Car sharing Times Car **chỉ nhận thẻ tín dụng** |
| **Tiền mặt** | Chỉ tại cửa hàng, không áp dụng cho hạng xe chỉ nhận thẻ. Phải chứng minh thân phận: Toyota yêu cầu bằng lái + giấy tờ xác nhận địa chỉ; Nippon yêu cầu có thẻ tín dụng còn hạn hoặc giấy tờ bổ sung |
| **Thẻ ghi nợ / thẻ trả trước** | Toyota: chỉ tại cửa hàng, xử lý như tiền mặt. Nippon: nhận thẻ có logo quốc tế; **mỗi lần xác thực thẻ là trừ tiền thật**; thiếu số dư vào ngày nhận xe thì không thanh toán online được |
| **QR / ví điện tử** | Toyota **không nhận QR** (PayPay…). Suica, QUICPay được nhắc đến ở một số bài viết nhưng chưa có xác nhận chính thức |
| **Điểm thưởng / dặm bay** | Dùng để giảm giá (điểm hội viên Nippon, giảm giá hội viên Toyota) |
| **Doanh nghiệp** | Times Car có gói hội viên cho doanh nghiệp và hộ kinh doanh. **Chưa xác minh** được hãng nào cho trả bằng hóa đơn cuối tháng (請求書払い) |

### Tiền cọc

- Thường là **giữ tạm một khoản trên thẻ tín dụng** (pre-authorization), không thu cọc tiền mặt.
- Một số trang trung gian có gói "không cần cọc" nếu khách trả trước toàn bộ.

## 7. Bằng lái cho người nước ngoài

- Nhật chỉ chấp nhận **bằng lái quốc tế (IDP) cấp theo Công ước Geneva 1949**.
  IDP theo Công ước Vienna 1968 không hợp lệ.
- Bằng của Thụy Sĩ, Đức, Pháp, Bỉ, Monaco, Đài Loan được dùng kèm bản dịch (thỏa thuận riêng).
- **Việt Nam không thuộc diện này** → người Việt **không lái xe ở Nhật được bằng bằng Việt hay IDP**.
- Cách duy nhất là **đổi sang bằng Nhật (外免切替)**. Từ **1/10/2025** thủ tục bị siết chặt:
  - Phải có thẻ cư trú (住民票).
  - Lý thuyết: bỏ câu hỏi hình minh họa, tăng lên 50 câu, phải đạt **từ 90%** (như thi mới).
  - Thực hành: thêm bài qua vạch sang đường, chấm lỗi như thi mới.
  - Báo chí đưa tin tỷ lệ đậu lý thuyết có nơi giảm từ ~90% xuống ~35% (số liệu báo chí, không phải thống kê chính thức).
  - Năm 2024 có 75.905 người đổi bằng, người Việt là nhóm đông nhất.

## 8. Gợi ý quy tắc nghiệp vụ cho dự án

Các ý dưới đây là **gợi ý để owner cân nhắc**, không phải quyết định:

- **Giá:** tính theo mốc 6/12/24 giờ + quá giờ, tự chọn cách rẻ nhất; giá theo hạng xe, vùng, mùa; giảm giá hội viên.
- **Phí hủy:** bảng phí theo số ngày trước khi nhận xe; no-show sau 1 giờ.
- **Bảo hiểm:** CDW và gói miễn NOC là tùy chọn, chỉ thêm được trước khi nhận xe.
- **Trạng thái đơn:** `reserved → checked_out → returned → settled`, nhánh `cancelled`, `no_show`.
- **Bằng lái:** lưu loại bằng, quốc gia cấp, ngày hết hạn; chặn đặt xe nếu bằng không hợp lệ.
- **Thanh toán:**
  - Ghi lại phương thức, thời điểm (trả trước / khi nhận / khi trả) và trạng thái (đang giữ / đã thu / đã hoàn).
  - Mỗi hạng xe quy định phương thức được phép (xe cao cấp chỉ nhận thẻ tín dụng).
  - Trả tiền mặt cần giấy tờ thân phận đã xác minh.
  - Phí hủy trừ vào tiền trả trước, phần còn lại hoàn cho khách.
  - Một đơn có nhiều lần thanh toán → bảng `payments` riêng, quan hệ nhiều–một với `bookings`.
  - Dùng chế độ test của Stripe để luyện luồng giữ tiền / thu tiền / hoàn tiền.

---

## Nguồn

**Giá, quy trình, điều khoản**
- [Toyota Rent a Car – cách tính giá](https://rent.toyota.co.jp/static/system/price/index.html)
- [Toyota Rent a Car – bảng giá theo hạng xe](https://rent.toyota.co.jp/service/car/class/charge.aspx)
- [Nippon Rent-A-Car – điều khoản thuê xe](https://www.nipponrentacar.co.jp/service/kiyaku.htm)
- [Jcation – quy trình từ nhận đến trả xe](https://jcation.com/blog/?p=25153)

**Bảo hiểm và NOC**
- [Nippon Rent-A-Car – gói bảo hiểm và NOC](https://www.nipponrentacar.co.jp/car_price/coverageoption.html)
- [Trung tâm Đời sống Quốc dân – cảnh báo về NOC](https://www.kokusen.go.jp/news/data/n-20250328_1.html)
- [Kuruma News – các trường hợp bị tính NOC](https://kuruma-news.jp/post/667525)
- [Tokuten Ryoko – mức NOC tham khảo](https://www.tokutenryoko.com/qa/5/57)

**Thanh toán**
- [Toyota Rent a Car – thời điểm và phương thức thanh toán](https://rent.toyota.co.jp/static/guide/payment/index.html)
- [Toyota Rent a Car – FAQ](https://rent.toyota.co.jp/static/inquiry/faq/using.html)
- [Toyota Rent a Car – sổ tay hướng dẫn (HIS)](https://domestic-rental-car.his-j.com/brc/brcpdf/1/infos/4_base_info.pdf)
- [Nippon Rent-A-Car – lưu ý về phương thức thanh toán](https://www.nipponrentacar.co.jp/service/info/info133.htm)
- [Nippon Rent-A-Car – thanh toán thẻ online](https://www.nipponrentacar.co.jp/irc/credit.html)
- [Nippon Rent-A-Car – lưu ý khi dùng thẻ ghi nợ](https://www.nipponrentacar.co.jp/irc/credit/debit.html)
- [Nippon Rent-A-Car – FAQ](https://www.nipponrentacar.co.jp/s/howto/faq4.html)
- [Pricey – thanh toán thuê xe Toyota](https://www.pricey.jp/web/articles/6003)
- [Pricey – thanh toán thuê xe Nippon](https://www.pricey.jp/web/articles/5959)
- [Pricey – thanh toán Times Car](https://www.pricey.jp/web/articles/5811)
- [Skyscanner – phí và cách thanh toán khi thuê xe](https://www.skyscanner.jp/carhire/advice/car-hire-fees-and-payments-explained)
- [Discover Cars – gói không cần cọc](https://www.discovercars.com/ja/help/articles/before-you-book/booking-basics/what-is-the-deposit-free-option)
- [Times Car – thông báo về thời điểm trừ tiền (2016)](https://share.timescar.jp/news/2016/0411.html)
- [Times Car – đăng ký cho hộ kinh doanh](https://share.timescar.jp/view/registCorp/sole/apply.jsp?i=sp44985)
- [Car Days – cách thanh toán car sharing](https://car-days.fun/blog/column/carshare/52267)

**Thị trường**
- [Statista – quy mô đội xe car sharing theo công ty](https://www.statista.com/statistics/1490391/japan-car-sharing-fleet-size-by-company)
- [Statista – lượt đặt xe theo thương hiệu](https://statista.com/forecasts/1409713/car-rental-bookings-by-brand-in-japan)

**Bằng lái**
- [Cảnh sát Tokyo – bằng lái quốc tế](https://www.keishicho.metro.tokyo.lg.jp/multilingual/english/traffic_safety/drivers_licenses/index.files/kokusaimenkyo_english.pdf)
- [JAL – thuê xe ở Nhật](https://www.jal.co.jp/in/en/guide-to-japan/plan-your-trip/tips/how-to-rent-a-car-in-japan/)
- [Toyota Rent a Car – IDP Geneva 1949](https://rent.toyota.co.jp/global_eng/license-flow/geneva/)
- [Cabinet Secretariat – các biện pháp về đổi bằng nước ngoài](https://www.cas.go.jp/jp/seisaku/symbiotic_society/pdf/Initiatives_egarding_foreign_license_conversion.pdf)
- [Cảnh sát Aichi – thay đổi thủ tục đổi bằng](https://www.pref.aichi.jp/police/menkyo/tetsuzuki/menkyoshiken/images/gaimenhenkou0727.pdf)
- [Gendai – tỷ lệ đậu đổi bằng giảm mạnh](https://gendai.media/articles/-/164226)
