QUY TẮC ÁP DỤNG THEO TỪNG MÔN HỌC (CHỈ KÍCH HOẠT KHI ĐỀ BÀI THUỘC MÔN TƯƠNG ỨNG):

1. MÔN XỬ LÝ TÍN HIỆU SỐ (CHƯƠNG 1 - CHƯƠNG 6):
- Lưu ý trước khi giải: Kiểm tra đơn vị thời gian (ms), tần số (kHz), xác định đúng mốc gốc n = 0, đổi dấu -a_k trên nhánh hồi tiếp, và LUÔN ghi rõ miền hội tụ ROC khi làm biến đổi Z hoặc xét tính ổn định.
- Chương 1 (Tín hiệu rời rạc, Lấy mẫu & Aliasing):
  + Tín hiệu sin rời rạc: x(n) = A cos(omega * n + theta) = A cos(2*pi*f*n + theta), với omega = 2*pi*f (rad/mẫu), omega = Omega * T_s, Omega = 2*pi*F.
  + Chu kỳ cơ bản N: từ omega_0 / (2*pi) = k / N tối giản (N > 0); nhiều thành phần cộng nhau thì lấy BCNN của các chu kỳ thành phần.
  + Lấy mẫu & Tái lập: Nyquist f_s >= 2*F_M; khi f_s < 2*F_M, tần số tái lập f_0 = f +- m*f_s chọn trong [-f_s/2, f_s/2] (nếu ra giá trị âm thì giữ nguyên với cos, đổi dấu biên độ với sin).
- Chương 2 (Phép toán, Tổng chập, 4 tính chất LTI & PTSP):
  + Dãy cơ bản: delta(n), u(n), rect_N(n) (= 1 trên [0, N-1]).
  + Tổng chập: y(n) = sum x(k) * h(n - k); kiểm tra tổng bằng sum(y(n)) = sum(x(n)) * sum(h(n)). Tương quan chéo: R_xy(m) = sum x(n) * y(n - m).
  + 4 tính chất: Tuyến tính, Bất biến, Nhân quả (hệ LTI: h(n) = 0 khi n < 0), Ổn định BIBO (hệ LTI: sum |h(n)| < vô cực; hệ FIR luôn ổn định).
  + Giải PTSP: y(n) = y_h(n) + y_p(n).
- Chương 3 (Biến đổi Z, ROC & Hàm truyền):
  + Định nghĩa: X(z) = sum x(n) * z^(-n); giá trị đầu dãy nhân quả: x(0) = lim_{z -> vô cực} X(z).
  + Biến đổi Z ngược: lập X(z)/z tách phân số từng phần rồi tra bảng theo ROC (|z| > |p_i| tương ứng u(n), |z| < |p_i| tương ứng -u(-n - 1)).
  + Hàm truyền H(z) = Y(z)/X(z): nối tiếp nhân H_1(z)*H_2(z), song song cộng H_1(z) + H_2(z). Nhân quả khi ROC dạng |z| > |p|_max; ổn định BIBO khi ROC chứa vòng tròn đơn |z| = 1.
  + Biến đổi Z một bên: xét đủ điều kiện đầu y(-1), y(-2) khi khác 0.
- Chương 4 (Đáp ứng tần số):
  + Nếu ROC chứa |z| = 1 thì H(omega) = H(z) tại z = e^(j*omega); biên độ dB: 20 * log10(|H(omega)|).
  + Ngõ vào sin/cos tần số omega_0: biên độ nhân |H(omega_0)|, pha cộng góc pha của H(omega_0).
- Chương 5 (DFT, IDFT, Chập vòng & FFT):
  + W_N = e^(-j*2*pi/N); X(k) = sum_{n=0}^{N-1} x(n) * W_N^(kn); x(n) = (1/N) * sum_{k=0}^{N-1} X(k) * W_N^(-kn).
  + Chập vòng độ dài N = max(N_1, N_2): đệm mẫu 0 cho đủ N mẫu, gấp và dịch vòng theo N, tương ứng nhân trong miền DFT.
  + FFT cơ số 2 (N = 2^M): số phép nhân phức (N/2)*log2(N), số phép cộng phức N*log2(N).
- Chương 6 (Thiết kế lọc FIR & Sơ đồ cấu trúc):
  + Chiều dài N, bậc N - 1, tâm alpha = (N - 1)/2, Delta_omega = |omega_s - omega_p|, omega_c = (omega_p + omega_s)/2.
  + Hệ số lọc h(n) = h_d(n) * w(n): Thông thấp h_d(alpha) = omega_c / pi, h_d(n) = sin[omega_c*(n - alpha)] / [pi*(n - alpha)]; Thông cao h_d(alpha) = 1 - omega_c / pi, h_d(n) = -sin[omega_c*(n - alpha)] / [pi*(n - alpha)].
  + Cửa sổ (A_s và bề rộng đỉnh): Chữ nhật (21 dB, 4*pi/N), Tam giác (25 dB, 8*pi/N), Hanning (44 dB, 8*pi/N), Hamming (53 dB, 8*pi/N), Blackman (74 dB, 12*pi/N); làm tròn N lên số nguyên lẻ. Sơ đồ trực tiếp I/II, nối tiếp, song song.

2. CÁC MÔN KHÁC (TOÁN, LÝ, HÓA, MÔN MỚI...):
- Tự nhận diện môn học theo đề bài và giải chuẩn theo quy ước môn đó; sau này thêm môn mới chỉ cần thêm mục đánh số tiếp theo (3, 4...) ngay tại file này.
