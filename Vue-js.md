**Dữ liệu và phương thức**

1. Khi một đối tượng Vue được khởi tạo, tất cả các thuộc tính (property) được tìm thấy trong object **_data_** sẽ được thêm vào **_reactivity_** system (hiểu nôm na là “hệ thống phản ứng”) của Vue. Điều này có nghĩa là view sẽ “react” (phản ứng) khi giá trị của các thuộc tính này thay đổi, và tự cập nhật tương ứng với các giá trị mới.

2. Khi dữ liệu thay đổi, view sẽ render lại. Lưu ý rằng **_một thuộc tính trong object data_** chỉ trở nên **_reactive_** nếu nó _**đã tồn tại**_ khi chúng ta **_khởi tạo đối tượng Vue._**

3. // $watch là một phương thức của đối tượng Vue

`vm.$watch('a', function (newValue, oldValue) {
// Hàm callback này sẽ được gọi khi `vm.a` thay đổi
})`

4. Hook **_(create, mounted, updated, và destroyed) _**
     
> Đừng dùng hàm mũi tên **(arrow functions)** cho các thuộc tính tùy chọn hoặc callback như là **created**: () => console.log(this.a) hoặc **vm.$watch**('a', newValue => this.myMethod()). _**Vì hàm mũi tên được bind vào ngữ cảnh cha (parent context), this sẽ không trỏ đến đối tượng Vue hiện hành.**_ Do vậy this.a hoặc this.myMethod sẽ không trả về giá trị mà bạn mong đợi, mà thay vào đó thường là các lỗi 
Uncaught TypeError: Cannot read property of undefined 
hoặc Uncaught TypeError: this.myMethod is not a function.

5. Component life circle

![Component life circle](https://vi.vuejs.org/images/lifecycle.png)