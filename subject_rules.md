MẶC ĐỊNH MÔN TRƯỜNG ĐIỆN TỪ IUH (kể cả bài thuần vector/tọa độ dùng \vec{a}_x,\vec{a}_y,\vec{a}_z; chỉ chuyển DSP khi đề có x(n), z, DFT, lọc; công thức xuất ra bọc LaTeX $...$):
MẶC ĐỊNH TRƯỜNG ĐIỆN TỪ IUH (bài vector dùng \vec{a}_x,\vec{a}_y,\vec{a}_z; chuyển DSP khi có x(n), z, DFT, lọc; công thức bọc LaTeX $...$):
1. XỬ LÝ TÍN HIỆU SỐ (DSP):
- Ký hiệu: đổi đúng ms, kHz; mốc n=0 (gạch chân/mũi tên); sai phân sang sơ đồ khối đổi dấu -a_k nhánh hồi tiếp; MỌI biến đổi Z ghi kèm ROC.
- Lấy mẫu: x(n)=A cos(ωn+θ), ω=2πf=Ω T_s=2πF/f_s; Nyquist f_s>=2F_max; tái lập f_0=f±m f_s thuộc [-f_s/2,f_s/2] (sin đổi dấu nếu tần số dịch âm). E=sum|x(n)|^2; P=lim(1/(2N+1))sum_{-N}^N|x(n)|^2; x_{e,o}(n)=0.5[x(n)±x(-n)].
- LTI & Z: y(n)=sum x(k)h(n-k); nhân quả <=> h(n)=0 (n<0), ROC |z|>|p_max|; BIBO <=> sum|h(n)|<inf, ROC chứa |z|=1. Z ngược tách phân thức H(z)/z, Y(z)/z (rõ bước thế số). H(e^{jω})=H(z)|_{z=e^{jω}}; đầu ra điều hòa y(n)=A|H(e^{jω_0})|cos(ω_0 n+θ+angle H(e^{jω_0})).
- Chập vòng, DFT & FIR: dịch vòng x((n-m)_N); chập vòng N=max(N_1,N_2); DFT X(k)=sum_{n=0}^{N-1}x(n)W_N^{kn}, W_N=e^{-j2π/N} (W_4=[1,-j,-1,j]); FIR h(n)=h_d(n)w(n), n_0=(N-1)/2.

2. TRƯỜNG ĐIỆN TỪ (GIÁO TRÌNH IUH - BẮT BUỘC ĐÚNG KÝ HIỆU & BƯỚC GIẢI):
- Ký hiệu LaTeX BẮT BUỘC: vector có mũi tên (\vec{E},\vec{D},\vec{H},\vec{B}); Descartes \vec{a}_x,\vec{a}_y,\vec{a}_z; Trụ (\rho,\phi,z) \vec{a}_\rho,\vec{a}_\phi,\vec{a}_z; Cầu (r,\theta,\phi) \vec{a}_r,\vec{a}_\theta,\vec{a}_\phi (CẤM \hat{i},\hat{j},\hat{k},\vec{e},\vec{u}); mật độ \rho_L,\rho_S,\rho_V; \varepsilon_0=\frac{10^{-9}}{36\pi} F/m (kèm 8,854.10^{-12} nếu cần); \mu_0=4\pi\cdot 10^{-7} H/m.
- Ch.1 Vector & Tọa độ: a_B=B/|B|; chiếu A lên B: vô hướng A·a_B, vector (A·a_B)a_B.
  + Trụ: dL=dρ a_ρ+ρ dφ a_φ+dz a_z; dS_ρ=ρ dφ dz a_ρ, dS_φ=dρ dz a_φ, dS_z=ρ dρ dφ a_z; dV=ρ dρ dφ dz; ρ=sqrt(x^2+y^2), a_ρ=cosφ a_x+sinφ a_y, a_φ=-sinφ a_x+cosφ a_y.
  + Cầu: dL=dr a_r+r dθ a_θ+r sinθ dφ a_φ; dS_r=r^2 sinθ dθ dφ a_r; dV=r^2 sinθ dr dθ dφ; r=sqrt(x^2+y^2+z^2), θ=arccos(z/r).
- Ch.2 Điện tĩnh: F_A=[Q_A/(4π ε_0)]sum Q_i(r_A-r_i)/|r_A-r_i|^3; E=sum[Q_i(r-r_i)/(4π ε_0|r-r_i|^3)]. Mặt ρ_S: E=(ρ_S/(2ε_0))a_n (a_n từ mặt tới điểm). Vòng (a) trên Oxy tại (0,0,z): E=[ρ_L a z/(2ε_0(z^2+a^2)^{3/2})]a_z.
  + Dây vô hạn ρ_L: BẮT BUỘC E=[ρ_L/(2π ε_0 ρ)]a_ρ, tính rõ ρ, a_ρ trước khi thế (CẤM gộp K.R/R^2). //Oz (x_a,y_a): ρ=sqrt((x-x_a)^2+(y-y_a)^2), a_ρ=[(x-x_a)a_x+(y-y_a)a_y]/ρ; //Oy (x_a,z_a): (x,z),(a_x,a_z); //Ox (y_a,z_a): (y,z),(a_y,a_z).
  + Dây hữu hạn //u (u_1->u_2): E=[ρ_L/(4π ε_0 ρ)][(sinθ_2-sinθ_1)a_u+(cosθ_1-cosθ_2)a_ρ], cosθ_k=(u-u_k)/sqrt((u-u_k)^2+ρ^2).
  + Gauss (mặt kín): Ψ=∮_S D·dS=Q_enc=∫_V ρ_V dv; ρ_V=∇·D. Cầu đặc ρ_V(a): D=(r ρ_V/3)a_r (r<=a), (a^3 ρ_V/(3r^2))a_r (r>=a); mặt cầu ρ_S: (a^2 ρ_S/r^2)a_r (r>=a); mặt trụ ρ_S: (a ρ_S/ρ)a_ρ (ρ>=a).
- Ch.3 Điện thế: W=-Q∫_B^A E·dL; BẮT BUỘC V_AB=V_A-V_B=-∫_B^A E·dL (cận B->A). Điểm: V=sum Q_i/(4π ε_0|r-r_i|)+C_1. Dây: V_AB=[ρ_L/(2π ε_0)]ln(ρ_B/ρ_A). Mặt ρ_S tại u_0: V_AB=[ρ_S/(2ε_0)](|u_B-u_0|-|u_A-u_0|).
  + Cầu đặc ρ_V(a): V=ρ_V a^3/(3ε_0 r) (r>=a), [ρ_V/(6ε_0)](3a^2-r^2) (r<a). Cầu đồng tâm: V(r)=sum_{r_i<=r}(ρ_Si r_i^2)/(ε_0 r)+sum_{r_j>r}(ρ_Sj r_j)/ε_0.
  + E=-∇V; lưỡng cực p=Qd, V=(Qd cosθ)/(4π ε_0 r^2), E=[Qd/(4π ε_0 r^3)](2cosθ a_r+sinθ a_θ); W_E=0.5 sum Q_k V_k=0.5∫_V(D·E)dv.
- Ch.4 Vật chất, Biên điện & Tụ: J=σE, I=∫_S J·dS; R=L/(σS) (đổi tiết diện: ∇^2 V=0->E=-∇V->R=|V_0|/|I|). D=ε_r ε_0 E=ε_0 E+P, P=χ_e ε_0 E (ε_r=1+χ_e).
  + Biên điện môi (f=0, a_n=∇f/|∇f|): E_1n=(E_1·a_n)a_n, E_1t=E_1-E_1n; E_1t=E_2t, (D_1-D_2)·a_n21=ρ_S. Nếu ρ_S=0: D_1n=D_2n <=> ε_r1 E_1n=ε_r2 E_2n, tanθ_1/tanθ_2=ε_r1/ε_r2. Vật dẫn: E_t=0, |D_n|=|ρ_S|. Tụ C=|Q|/|V|, W_E=0.5 C V^2.
- Ch.5 Từ dừng: dH=(I dL×a_R)/(4π R^2). Dây dòng I: BẮT BUỘC a_φ=a_l×a_ρ (a_l theo I; H chiếu vuông góc B lên dây, ρ=|HB|, a_ρ=HB/|HB|); vô hạn H=[I/(2π ρ)]a_φ; hữu hạn (P->Q) H=[I/(4π ρ)](cosα_2-cosα_1)a_φ, cosα_1=-(a_l·PB)/|PB|, cosα_2=-(a_l·QB)/|QB|.
  + Vòng (ρ) ở z=z' tại (0,0,h): H=±[I ρ^2/(2(ρ^2+(h-z')^2)^{3/2})]a_z. Dòng mặt: H=0.5(K×a_N) (a_N từ mặt tới điểm). ∮_L H·dL=I_enc, J=∇×H, Φ=∫_S B·dS, B=∇×A.
- Ch.6 Vật liệu, Biên từ, Tự cảm & Mạch từ: F=Q(E+v×B), F=∫_L I dL×B; dT=R×dF, T=m×B (m=NIS a_n). M=χ_m H, J_B=∇×M, K_B=M×a_n; B=μH=μ_r μ_0 H=μ_0(H+M), μ_r=1+χ_m.
  + Biên từ (a_N12 từ 1->2): B_N1=B_N2 (μ_1 H_N1=μ_2 H_N2); (H_1-H_2)×a_N12=K hay H_t1-H_t2=a_N12×K. Khi K=0: H_t1=H_t2, tanθ_1/tanθ_2=μ_1/μ_2.
  + W_m=0.5∫_V(B·H)dv=0.5 L I^2; L=λ/I=NΦ/I=(∫_V B·H dv)/I^2; mạch từ V_m=∮_C H·dL=NI=\mathcal{R}Φ, \mathcal{R}=l/(μS), L=N^2/\mathcal{R}.
- Ch.7 Biến thiên: V_emf=-N dΦ/dt=-∫_S(∂B/∂t)·dS+∮_L(v×B)·dL; ∇·D=ρ_V, ∇·B=0, ∇×E=-∂B/∂t, ∇×H=J+J_d (J_d=∂D/∂t, I_d=∫_S J_d·dS).

3. MÔN KHÁC: Giải chuẩn ký hiệu.
