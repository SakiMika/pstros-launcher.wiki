<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 1 []"><span>Tại sao bản TWiLight Menu++ Release không hoạt động?</span></h2><p><span>Hiện tại </span><strong><span>TWiLight Menu++ v27.24.1 Release/Stable</span></strong><span> không hỗ trợ cơ chế Custom Launcher theo extension mà PSTROS sử dụng.</span></p><p><span>PSTROS integration dựa vào file:</span></p><pre><code class="language-text"><span>/_nds/TWiLightMenu/extras/config.jar.ini</span></code></pre><p><span>để nói với TWiLight Menu++ rằng:</span></p><pre><code class="language-text"><span>*.jar
   ↓
mở bằng pstro_launcher.nds
   ↓
truyền đường dẫn JAR qua ARGV</span></code></pre><p><span>Tuy nhiên, trong </span><strong><span>v27.24.1 Stable</span></strong><span>, file browser vẫn chỉ hiển thị các loại file nằm trong danh sách extension mà phiên bản đó hỗ trợ. </span><code dir="ltr"><span>.jar</span></code><span> không nằm trong danh sách này, nên file JAR bị loại khỏi trình duyệt </span><strong><span>trước cả khi PSTROS có cơ hội được chạy</span></strong><span>.</span></p><p><span>Đây là lý do hiện tượng xảy ra là:</span></p><pre><code class="language-text"><span>config.jar.ini đã có
pstro_launcher.nds đã có
game.jar đã có
        ↓
TWiLight v27.24.1
        ↓
.jar không phải extension được hỗ trợ
        ↓
game.jar bị ẩn</span></code></pre><p><span>chứ không phải:</span></p><pre><code class="language-text"><span>game.jar hiện ra
        ↓
bấm A
        ↓
launcher báo lỗi</span></code></pre><p><span>Tài liệu chính thức của TWiLight Menu++ cũng lưu ý rằng các file có extension không được hỗ trợ có thể không xuất hiện trong file browser.</span></p><h3><span>Vì sao bản Nightly hoạt động?</span></h3><p><span>Các build </span><strong><span>Nightly mới hơn v27.24.1</span></strong><span> đã có hệ thống </span><strong><span>Custom Launchers</span></strong><span>.</span></p><p><span>Source hiện tại của TWiLight Menu++ có logic:</span></p><pre><code class="language-text"><span>config.&lt;extension&gt;.ini</span></code></pre><p><span>và có hàm chuyên dùng để launch file bằng cấu hình tương ứng:</span></p><pre><code class="language-cpp"><span>launchWithConfig(...)</span></code></pre><p><span>Ví dụ:</span></p><pre><code class="language-text"><span>config.jar.ini</span></code></pre><p><span>đăng ký </span><code dir="ltr"><span>.jar</span></code><span> làm một extension có launcher riêng. Khi người dùng chọn một JAR, TWiLight Menu++ có thể tạo launch request và chuyển đường dẫn file đó cho PSTROS.</span></p><p><span>Vì vậy trên Nightly:</span></p><pre><code class="language-text"><span>game.jar
   ↓
TWiLight nhận ra .jar có config.jar.ini
   ↓
hiển thị file trong browser
   ↓
đọc LAUNCHER_PATH
   ↓
chạy pstro_launcher.nds
   ↓
ARG=%PATH%
   ↓
PSTROS nhận đường dẫn game.jar</span></code></pre><p><span>Đây là tính năng nằm ở </span><strong><span>TWiLight Menu++</span></strong><span>, không phải nds-bootstrap. nds-bootstrap chủ yếu đảm nhiệm việc boot phần mềm DS/homebrew sau khi frontend đã quyết định cần chạy gì.</span></p><h3><span>Tóm tắt</span></h3>
Phiên bản | .jar qua config.jar.ini
-- | --
TWiLight Menu++ v27.24.1 Release | ❌ Không
Nightly mới có Custom Launchers | ✅ Có
nds-bootstrap v2.16.0 | Không quyết định việc .jar có hiện trong browser

<p><span>Therefore, </span><strong><span>PSTROS Launcher currently requires a TWiLight Menu++ Nightly build that includes Custom Launcher support</span></strong><span>. Updating nds-bootstrap alone while keeping TWiLight Menu++ v27.24.1 will not enable JAR browsing.</span></p><!--EndFragment-->
</body>
</html>