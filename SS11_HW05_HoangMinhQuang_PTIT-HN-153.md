1. Thiết kế luồng xử lý (Input / Output / Sơ đồ xử lý)
Thành phần Dữ liệu
Input (Dữ liệu đầu vào):

orderAmount (double): Tổng giá trị đơn hàng (VNĐ).

isWeekend (boolean): Đơn hàng được mua vào cuối tuần (Thứ 7, Chủ Nhật) hay không.

isVip (boolean): Khách hàng có phải là thành viên hạng VIP hay không.

Output (Kết quả trả về):

loyaltyPoints (long): Tổng số điểm thưởng tích lũy hợp lệ (Làm tròn xuống theo đơn vị điểm).

Sơ đồ xử lý Logic (ASCII Diagram)

[Input: orderAmount, isWeekend, isVip]
                  │
                  ▼
         {orderAmount < 0?} ───(Yes)───► [Ném ngoại lệ IllegalArgumentException]
                  │
                (No)
                  ▼
   [Bước 1: Tính điểm cơ sở] ───► công thức: points = orderAmount / 100000
                  │
                  ▼
         {isWeekend == true?} ──(Yes)──► [Bước 2: Nhân đôi điểm] ──► points * 2
                  │
                (No)
                  ▼
           {isVip == true?} ────(Yes)──► [Bước 3: Cộng 20% điểm VIP] ──► points * 1.2
                  │
                (No)
                  ▼
    [Bước 4: Làm tròn xuống thành số nguyên]
                  │
                  ▼
     [Output: Trả về loyaltyPoints]

    
2. Thiết kế Mega-Prompt (Quy trình tích hợp trọn gói)

Vai trò: Đóng vai là một AI Solution Architect kiêm Senior Java Developer. 

Mục tiêu: Nhiệm vụ của bạn là chuyển hóa các yêu cầu kinh doanh (Business Rules) thô dưới đây thành một lớp Java (LoyaltyPointsCalculator) đạt chuẩn Production và bộ mã nguồn Unit Test (JUnit 5) đi kèm.

Ngữ cảnh: Yêu cầu nghiệp vụ (Loyalty Points Rules):
1. Điểm cơ sở: Cứ mỗi 100.000 VNĐ chi tiêu sẽ nhận được 1 điểm thưởng (Phần dư dưới 100.000 VNĐ không tính điểm).
2. Ưu đãi cuối tuần: Nếu đơn hàng phát sinh vào ngày cuối tuần (Thứ 7 hoặc Chủ Nhật), tổng số điểm thưởng của bước trước sẽ được nhân đôi (* 2).
3. Ưu đãi hạng VIP: Nếu khách hàng là thành viên VIP, họ sẽ được cộng thêm 20% vào số điểm cuối cùng sau khi đã áp dụng tất cả các ưu đãi khác (sau ưu đãi cuối tuần). Điểm cuối cùng sẽ được làm tròn xuống thành số nguyên (long).

Ràng buộc: Bạn hãy thực hiện trọn gói các tác vụ sau trong một lần phản hồi:

Tác vụ 1: Sinh mã nguồn Java (LoyaltyPointsCalculator)
- Viết phương thức `public long calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)`.
- Áp dụng các kỹ thuật phòng vệ mã nguồn (Defensive Programming): Ném ra `IllegalArgumentException` nếu `orderAmount` < 0.
- Viết Javadoc chuẩn chỉnh giải thích rõ các tham số, quy tắc tính toán và các ngoại lệ ném ra.

Tác vụ 2: Viết JUnit 5 Unit Test
- Tạo lớp `LoyaltyPointsCalculatorTest` kiểm thử đầy đủ các kịch bản sau:
  1. Happy Path thường: Đơn hàng ngày thường, không VIP (Ví dụ: 250.000 VNĐ -> 2 điểm).
  2. Happy Path cuối tuần: Đơn hàng cuối tuần, không VIP (Ví dụ: 250.000 VNĐ -> 4 điểm).
  3. Happy Path VIP: Đơn hàng ngày thường, có VIP (Ví dụ: 500.000 VNĐ -> 5 điểm * 1.2 = 6 điểm).
  4. Combo Cuối tuần + VIP: Đơn hàng cuối tuần, có VIP (Ví dụ: 500.000 VNĐ -> 5 điểm * 2 * 1.2 = 12 điểm).
  5. Edge Case (Giá trị biên): Đơn hàng nhỏ hơn 100.000 VNĐ (Ví dụ: 99.000 VNĐ -> 0 điểm).
  6. Edge Case (Ngoại lệ): Đơn hàng có giá trị âm (< 0) -> Kiểm tra xem có ném đúng ngoại lệ không.

Định dạng: Chỉ trả về mã nguồn đặt trong các code block Java tương ứng, có phân tách rõ ràng. Không giải thích dông dài bên ngoài.

3. Kiểm chứng thực tế (Text Log cuộc hội thoại mô phỏng)
[HỆ THỐNG GHI NHẬN LOG PHẢN HỒI CỦA AI]

package com.techshop.loyalty;

/**
 * Lớp xử lý logic tính toán điểm thưởng tích lũy cho khách hàng (Loyalty Points).
 * Tuân thủ theo các quy định chiến dịch ưu đãi sale cuối tuần và chính sách thành viên VIP.
 */
public class LoyaltyPointsCalculator {

    /**
     * Tính toán tổng số điểm thưởng dựa trên giá trị đơn hàng, thời gian mua và hạng thành viên.
     * * @param orderAmount Tổng giá trị của đơn hàng (đơn vị: VNĐ). Phải lớn hơn hoặc bằng 0.
     * @param isWeekend   Trạng thái ngày mua hàng (true: Thứ 7/Chủ Nhật, false: Ngày trong tuần).
     * @param isVip       Trạng thái hạng khách hàng (true: Khách hàng VIP, false: Khách hàng thường).
     * @return Tổng số điểm thưởng tích lũy hợp lệ (kiểu long, đã làm tròn xuống).
     * @throws IllegalArgumentException nếu tổng giá trị đơn hàng nhỏ hơn 0.
     */
    public long calculatePoints(double orderAmount, boolean isWeekend, boolean isVip) {
        // Kiểm tra điều kiện dữ liệu đầu vào hợp lệ
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được nhỏ hơn 0.");
        }

        // Bước 1: Tính toán điểm thưởng cơ sở (100.000 VNĐ = 1 điểm, làm tròn xuống bằng cách ép kiểu nguyên)
        long basePoints = (long) (orderAmount / 100000);

        double totalPoints = basePoints;

        // Bước 2: Áp dụng hệ số nhân đôi nếu mua vào ngày cuối tuần
        if (isWeekend) {
            totalPoints *= 2;
        }

        // Bước 3: Cộng thêm 20% điểm thưởng nếu là khách hàng VIP
        if (isVip) {
            totalPoints *= 1.2;
        }

        // Bước 4: Làm tròn xuống và trả về kết quả số nguyên cuối cùng
        return (long) totalPoints;
    }
}

package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Lớp kiểm thử Unit Test cho tính năng tính điểm thưởng LoyaltyPointsCalculator.
 * Bao phủ toàn bộ các kịch bản luồng chính (Happy Path) và luồng ngoại lệ (Edge Cases).
 */
class LoyaltyPointsCalculatorTest {

    private LoyaltyPointsCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointsCalculator();
    }

    @Test
    @DisplayName("Kịch bản 1: Đơn hàng ngày thường, khách hàng thường")
    void testCalculatePoints_NormalDay_NormalUser() {
        // 250.000 VNĐ -> Điểm cơ sở = 2. Ngày thường (*1), Không VIP (*1) -> 2 điểm.
        long points = calculator.calculatePoints(250000, false, false);
        assertEquals(2, points);
    }

    @Test
    @DisplayName("Kịch bản 2: Đơn hàng cuối tuần, khách hàng thường")
    void testCalculatePoints_Weekend_NormalUser() {
        // 250.000 VNĐ -> Điểm cơ sở = 2. Cuối tuần (*2), Không VIP (*1) -> 4 điểm.
        long points = calculator.calculatePoints(250000, true, false);
        assertEquals(4, points);
    }

    @Test
    @DisplayName("Kịch bản 3: Đơn hàng ngày thường, khách hàng VIP")
    void testCalculatePoints_NormalDay_VipUser() {
        // 500.000 VNĐ -> Điểm cơ sở = 5. Ngày thường (*1), Khách VIP (*1.2) -> 6 điểm.
        long points = calculator.calculatePoints(500000, false, true);
        assertEquals(6, points);
    }

    @Test
    @DisplayName("Kịch bản 4: Đơn hàng cuối tuần, khách hàng VIP (Combo ưu đãi)")
    void testCalculatePoints_Weekend_VipUser() {
        // 500.000 VNĐ -> Điểm cơ sở = 5. Cuối tuần (*2) = 10. Khách VIP (*1.2) -> 12 điểm.
        long points = calculator.calculatePoints(500000, true, true);
        assertEquals(12, points);
    }

    @Test
    @DisplayName("Kịch bản 5: Giá trị biên - Đơn hàng không đủ mốc tích lũy điểm")
    void testCalculatePoints_EdgeCase_LowAmount() {
        // 99.000 VNĐ -> Điểm cơ sở = 0. Kết quả nhận về phải bằng 0 điểm.
        long points = calculator.calculatePoints(99000, true, true);
        assertEquals(0, points);
    }

    @Test
    @DisplayName("Kịch bản 6: Luồng ngoại lệ - Đơn hàng có giá trị âm")
    void testCalculatePoints_Exception_NegativeAmount() {
        // Giá trị đơn hàng < 0, hệ thống bắt buộc phải ném lỗi IllegalArgumentException
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculatePoints(-100000, false, false);
        });
        assertEquals("Giá trị đơn hàng không được nhỏ hơn 0.", exception.getMessage());
    }
}