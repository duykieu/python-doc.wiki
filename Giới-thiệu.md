Tài liệu tham khảo này mô tả về ngôn ngữ Python. Đây không phải là các hướng dẫn nhé.

Trong khi tôi cố gắng tóm lược ngắn gọn nhất có thể, tôi chọn Tiếng Anh hơn là các thông số kỹ thuật chính thức cho mọi thứ trừ các phân tích cú pháp và từ vựng. Điều này làm cho tài liệu trở nên dễ hiểu hơn cho các đọc giả ở trình độ trung bình, nhưng cũng chừa chỗ cho sự mơ hồ. Hậu quả là nếu bạn đến từ Sao Hoả và cố gắng làm lại ngôn ngữ này từ tài liệu này một mình, bạn có thể phải đoán mọi thứ và sự thật là có lẽ bạn biến chúng thành một ngôn ngữ hoàn toàn khác. Mặt khác nếu bạn sử dụng Python và tự hỏi rằng các quy tắc tóm lược ở một góc độ nào đó là gì thì tài liệu này sẽ dành cho bạn. Nếu bạn muốn biết định nghĩa chính thức về ngôn ngữ, có thể bạn sẽ lãng phí thời gian của mình, hoặc phát minh ra một cổ máy nhân bản (ko hiểu lắm).

Sẽ rất nguy hiểm nếu thêm quá nhiều các ví dụ chi tiết vào một tài liệu tham khảo, các ví dụ có thể sẽ thay đổi và có nhiều cách triển khai trên cùng một ngôn ngữ và chúng sẽ làm việc khác nhau. Mặt khác CPython là một cách triển khai được sử dụng rộng rãi (mặc dù các cách triển khai thay thế khác tiếp tục được hỗ trợ) và những điều kỳ quặc đặc biệt đôi khi được nhắc đến nhiều, đặc biệt khi việc triển khai áp đặt thêm các hạn chế. Vì vậy, bạn sẽ thấy những "chú ý khi triển khai" khắp tài liệu.

Mỗi triển khai Python đi kèm với một số module tích hợp chuẩn. Có một tài liệu mang tên [The Python Standard Library](https://docs.python.org/3/library/index.html#library-index). Một vài module tích hợp sẽ được nhắc đến khi chúng tương tác trong một nghĩa nào đó với định nghĩa ngôn ngữ.

## 1.1 Các triển khai thay thế

Mặc dù triển khai bằng Python được sử dụng nhiều nhất, tuy nhiên có những các triển khai thay thế khác được yêu thích đặc biệt ở một số đối tượng khác.

Các triển khai được biết đến bao gồm:

CPython

* Đây là phiên bản gốc và được duy trì nhiều nhất, viết bằng C. Các tính năng mới thường được xuất hiện ở đây đầu tiên.

Jython
* Triển khai Python trong Java. Bản triển khai này có thể sử dụng như một ngôn ngữ kịch bản cho ứng dụng Java hoặc có thể được dùng viết các ứng dụng sử dụng thư viện lớp của Java. Nó cũng thường được dùng để viết test cho các thư viện Java. Thông tin thêm có thể tìm trên [website Jython](http://www.jython.org/)

Python for .NET
* Triển khai này thực chất dùng CPython, nhưng là một ứng dụng quản trị .NET và làm cho các thư viện .NET có thể sẵn sàng để sử dụng. Nó được tạo ra bởi Brian Lloyd. Thông tin chi tiết có thể xem trên trang chủ của [Python for .NET](https://pythonnet.github.io/).

IronPython
* Một phiên bản thay thế khác cho .NET. Không giống như Python.NET, đây là một triển khai hoàn chỉnh tạo nên IL, và biên dịch thẳng code Python thành ngôn ngữ bậc thấp. Nó được tạo ra bởi Jim Hugunin, người này cũng là tác giả của Jthon. Thông tin chi tiết tại [đây](http://ironpython.net/).

PyPy
* Bộ triển khai này được viết hoàn toàn bằng Python. Nó hỗ trợ một số tính năng nâng cao mà không có trong các bản triển khai khác như hỗ trợ stackless và biên dịch Just in Time. Một trong các mục tiêu của dự án là khuyến nghị thử nghiệm với chính ngôn ngữ mà nó được viết ra (ở đây là Python). Thông tin thêm tại [đây](http://pypy.org/).

Mỗi một cách triển khai sẽ khác nhau theo cách nào đó từ ngôn ngữ cũng như tài liệu này, hoặc giới thiệu một thông tin cụ thể nào đó ngoài tài liệu chuẩn của Python. Vì vậy hãy tham khảo chính xác và cụ thể những gì mà bạn muốn. 













