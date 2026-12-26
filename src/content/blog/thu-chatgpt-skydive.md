---
title: "Mình đã thử ChatGPT Skydive – khi AI không chỉ tạo ra sản phẩm mà còn trực tiếp sử dụng công cụ như con người"
description: "Trải nghiệm ChatGPT Skydive trên Windows, những câu hỏi lớn dành cho cộng đồng artist khi AI trực tiếp thao tác phần mềm vẽ, cùng hạn mức sử dụng hiện tại."
pubDate: 2026-12-26
lang: vi
---

Cho những ai chưa biết thì ChatGPT Skydive là một trong những tính năng mới nhất của OpenAI, được ra mắt vào ngày 14/12/2026 và chính thức hỗ trợ Windows từ ngày 18/12.

Skydive cho phép bạn điều khiển máy tính bằng giọng nói hoặc câu lệnh văn bản, với tốc độ thao tác nhanh hơn 10 lần so với tính năng Computer Use trước đây của ChatGPT, theo công bố của OpenAI.

Thay vì liên tục chụp ảnh màn hình để phân tích rồi mới thực hiện từng hành động, Skydive có thể quan sát màn hình theo thời gian thực, trực tiếp di chuyển chuột, gõ phím và tương tác với các phần mềm trên máy tính. Thậm chí, nó còn có thể bắt đầu thực hiện yêu cầu ngay cả khi bạn chưa nói hết câu.

<figure class="figure-compact">
  <img src="/blog/thu-chatgpt-skydive/skydive-ui.png" alt="Giao diện thanh điều khiển ChatGPT Skydive trên Windows" width="320" height="128">
  <figcaption>Giao diện điều khiển tối giản của ChatGPT Skydive khi chạy trên Windows.</figcaption>
</figure>

Bạn có thể yêu cầu Skydive thực hiện đủ loại tác vụ, chẳng hạn như:

- Mở FL Studio và [nấu một con beat](https://youtu.be/1v_evend4Vc)
- Mở Minecraft và thử đánh bại Rồng Ender
- Điều hướng qua trình duyệt để hướng dẫn mình huỷ gói ChatGPT Business
- Build một game trên Roblox Studio

Tất nhiên, mức độ thành công còn phụ thuộc vào độ phức tạp của tác vụ và khả năng của phần mềm.

**Nhưng có một khả năng mà mình nghĩ sẽ khiến cộng đồng artist đặc biệt quan tâm, thậm chí là lo ngại.**

Skydive có thể nhìn vào một tấm sketch gốc, sau đó trực tiếp sử dụng Paint hoặc các phần mềm vẽ khác để tái tạo lại bức tranh đó.

Điều đáng nói ở đây là nó không sử dụng một mô hình tạo ảnh theo cách thông thường để generate ra một bức ảnh hoàn chỉnh, mà trực tiếp thao tác với các công cụ vẽ, tương tự như cách một người sử dụng phần mềm.

Trong bản demo này, mình chỉ sử dụng Microsoft Paint để minh hoạ khả năng của Skydive. Dưới đây là kết quả khi mình thử với [ảnh gốc của Ame-chan](https://www.deviantart.com/kintreatransparents/art/Ame-Chan-Render-1174053076) và phiên bản do Skydive trực tiếp tái tạo lại bằng các công cụ vẽ cơ bản trên Paint:

<div class="img-compare">
  <figure>
    <img src="/blog/thu-chatgpt-skydive/ame-chan-original.jpg" alt="Ảnh gốc Ame-chan dùng làm mẫu cho Skydive">
    <figcaption>Ảnh gốc Ame-chan</figcaption>
  </figure>
  <figure>
    <img src="/blog/thu-chatgpt-skydive/ame-chan-skydive.png" alt="Tranh Ame-chan do ChatGPT Skydive tự vẽ lại trên Microsoft Paint">
    <figcaption>Phiên bản Skydive tái tạo lại trên Microsoft Paint</figcaption>
  </figure>
</div>

Nếu sử dụng những phần mềm chuyên nghiệp hơn như Photoshop, Clip Studio Paint hay Krita, với nhiều công cụ và khả năng kiểm soát nét vẽ hơn, kết quả có tiềm năng trở nên chi tiết và thuyết phục hơn nữa.

Một vấn đề khác đáng quan tâm là khả năng nhận diện tác phẩm do AI tạo ra.

Do Skydive trực tiếp sử dụng phần mềm vẽ trên máy tính thay vì xuất ảnh từ một mô hình tạo ảnh chuyên dụng, sản phẩm cuối cùng không nhất thiết phải chứa những dấu nhận diện AI như SynthID hay metadata về nguồn gốc AI.

Mình cũng đã thử kiểm tra trực tiếp tấm ảnh do Skydive vẽ trên công cụ kiểm tra SynthID của Google ([synthid.com/image-detection](https://synthid.com/image-detection)), và kết quả cho thấy không phát hiện watermark SynthID:

<figure class="figure-compact">
  <img src="/blog/thu-chatgpt-skydive/synthid-check.jpg" alt="Kết quả kiểm tra trên công cụ SynthID của Google báo không phát hiện watermark SynthID">
  <figcaption>Kết quả kiểm tra tấm ảnh Skydive vẽ trên Microsoft Paint qua công cụ SynthID của Google (không phát hiện watermark SynthID).</figcaption>
</figure>

Về bản chất, đây vẫn là sản phẩm được tạo ra bởi AI, chỉ khác ở phương thức thực hiện.

Điều này đặt ra khá nhiều câu hỏi:

- Liệu file project, các layer hay thậm chí video ghi lại quá trình vẽ có còn đủ để chứng minh một tác phẩm được thực hiện hoàn toàn bởi con người?
- Làm thế nào để phân biệt giữa một artist thực sự và một AI đang thao tác trên chính những công cụ mà artist sử dụng?
- Việc tái tạo tác phẩm hoặc phong cách của một artist mà không có sự cho phép của họ sẽ được xử lý như thế nào?
- Ranh giới giữa việc sử dụng AI để hỗ trợ sáng tạo và việc để AI thực hiện toàn bộ quá trình sáng tạo sẽ nằm ở đâu?

Trước đây, khi nhắc đến AI Art, chúng ta thường nghĩ đến việc nhập prompt và nhận lại một bức ảnh. Nhưng với những công nghệ như Skydive, AI không nhất thiết phải tạo ảnh theo cách đó nữa. Nó có thể trực tiếp tham gia vào quy trình sáng tạo vốn được xem là của con người.

## Về hạn chế của Skydive

Một trong những hạn chế lớn nhất hiện tại, theo mình, là thời lượng sử dụng khá ít so với tiềm năng của tính năng này.

OpenAI đang cho phép người dùng ChatGPT Plus và Business Standard đủ điều kiện trải nghiệm Skydive với thời lượng 1 tiếng mỗi tuần. Tuy nhiên, đây chỉ là chương trình ưu đãi dịp lễ, kéo dài đến 1 giờ sáng ngày 3/1/2027 theo giờ Việt Nam.

Sau khi chương trình kết thúc, người dùng sẽ cần nâng cấp lên các gói phù hợp để tiếp tục sử dụng:

- Pro 100: 5 tiếng/tuần.
- Pro 200: 10 tiếng/tuần.
- Pro 500: 25 tiếng/tuần ở chế độ Default hoặc 2,7 tiếng ở chế độ Fastest.
- Business Premium: 5 tiếng/tuần.

Đây là thời lượng tương ứng nếu dành toàn bộ hạn mức sử dụng chung cho Skydive.

Ngoài ra, Skydive vẫn phụ thuộc vào tốc độ phản hồi của phần mềm, có thể thao tác sai và chưa thể đảm bảo hoàn thành chính xác mọi yêu cầu. Việc giám sát AI khi nó thực hiện những thao tác liên quan đến dữ liệu cá nhân hay các tệp quan trọng cũng là điều cần thiết.

## Kết luận

Đối với mình, Skydive là một tính năng cực kỳ tiện lợi và có tiềm năng thay đổi cách chúng ta tương tác với máy tính trong tương lai.

Nó có thể giúp người dùng tiết kiệm thời gian, tiếp cận những phần mềm phức tạp mà không cần mất quá nhiều công sức để học, tự động hoá các công việc lặp đi lặp lại và hỗ trợ những người gặp khó khăn khi sử dụng chuột hay bàn phím.

Tuy nhiên, đi cùng với sự tiện lợi đó là những vấn đề về quyền riêng tư, bản quyền, tính minh bạch, sự trung thực trong sáng tạo và giá trị lao động của con người.

Điều khiến mình quan tâm nhất về Skydive không chỉ là việc AI có thể tạo ra một sản phẩm giống con người, mà còn là việc AI đang dần có khả năng thực hiện cả quá trình tạo ra sản phẩm đó bằng chính những công cụ mà con người sử dụng.

Nếu trước đây chúng ta còn có thể dựa vào quy trình sáng tạo để phân biệt giữa sản phẩm của con người và sản phẩm của AI, thì trong tương lai, ngay cả quy trình đó cũng có thể không còn là bằng chứng đủ thuyết phục.

Skydive có thể là một công cụ hỗ trợ sáng tạo rất mạnh mẽ, nhưng nó cũng có thể trở thành công cụ để giả mạo quá trình sáng tạo.

Và có lẽ, công nghệ càng phát triển thì sự minh bạch và trung thực của người sử dụng AI sẽ càng trở nên quan trọng.

> **Khi AI không chỉ có thể bắt chước thành phẩm của con người, mà còn có thể bắt chước cả quá trình tạo ra thành phẩm đó, liệu chúng ta sẽ dựa vào đâu để phân biệt?**

---

### Nguồn tham khảo

- [Meet Skydive — OpenAI](https://openai.com/index/meet-skydive/)
- [Using Skydive on Mac and Windows — OpenAI Help Center](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)
- [Skydive Holiday Promo — OpenAI Help Center](https://help.openai.com/en/articles/20001753-skydive-holiday-promo)
