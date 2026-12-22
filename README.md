# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
```
clc;
clear;
scf(1);
clf();

Fs = 8000;
Fc = 1000;
N = 4;

H = iir(N,"lp","butt",Fc/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Low Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```
## PROGRAM (HPF): 
```
clc;
clear;
scf(2);
clf();

Fs = 8000;
Fc = 1000;
N = 4;

H = iir(N,"hp","butt",Fc/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth High Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```
## PROGRAM (BPF):
```
clc;
clear;
scf(3);
clf();

Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;

H = iir(N,"bp","butt",[F1 F2]/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Band Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```
## PROGRAM (BSF):
```
clc;
clear;
scf(4);
clf();

Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;

H = iir(N,"sb","butt",[F1 F2]/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Band Stop Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```
## OUTPUT (LPF) : 
<img width="1920" height="1200" alt="Screenshot 2026-12-22 223222" src="https://github.com/user-attachments/assets/e7c011b4-0486-426b-9d3c-0ef8753182c6" />


## OUTPUT (HPF) :
<img width="1920" height="1200" alt="Screenshot 2026-12-22 223401" src="https://github.com/user-attachments/assets/ac6d8a34-62da-4d11-b42d-441126c17c85" />


## OUTPUT (BPF) : 

<img width="1920" height="1200" alt="Screenshot 2026-12-22 223704" src="https://github.com/user-attachments/assets/bc9dad2c-ded5-48ed-93b4-f82139fb5245" />

## OUTPUT (BSF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a8b0f258-7a6d-4f4b-91c4-ba9021c23ccd" />

## RESULT: 
Thus, the IIR Butterworth low-pass, high-pass, band-pass and band-stop filters were designed, and their expected magnitude responses were obtained.
