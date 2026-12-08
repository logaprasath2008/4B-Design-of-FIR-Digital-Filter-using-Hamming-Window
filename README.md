# FIR-FILTER-DESIGN
# EXP 4 b: Design-of-FIR-Digital-Filter-using-Hamming-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Hamming-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```

clc;
close;

// Input values
M = input('Enter the Odd Filter Length = ');
Wc = input('Enter the Digital Cut off frequency = ');

// Center value
alpha = (M - 1) / 2;

// Ideal impulse response
for n = 1:M
    if (n == alpha + 1) then
        hd(n) = Wc / %pi;
    else
        hd(n) = sin(Wc * ((n - 1) - alpha)) / (((n - 1) - alpha) * %pi);
    end
end

// Hamming Window
for n = 1:M
    W(n) = 0.54 - (0.46 * cos((2 * %pi * (n - 1)) / (M - 1)));
end

// Windowing - Filter Coefficients
h = hd .* W;

disp(h, 'Filter Coefficients are');

// Frequency Response
[hzm, fr] = frmag(h, 256);

// Magnitude Response
subplot(2, 1, 1);
plot(2 * fr, hzm);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude');
title('Frequency Response of FIR LPF using Hamming Window');

// Magnitude Response in dB
hzm_dB = 20 * log10(hzm);

subplot(2, 1, 2);
plot(2 * fr, hzm_dB);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude in dB');
title('Frequency Response of FIR LPF using Hamming Window');
```
# MANUAL CALCULATION:

<img width="997" height="1599" alt="image" src="https://github.com/user-attachments/assets/bfd3e31f-798a-42ce-902a-1ab09af7abf4" />

<img width="1024" height="1600" alt="image" src="https://github.com/user-attachments/assets/de8301bb-347c-45a7-a777-a28de428855b" />

<img width="1299" height="1600" alt="image" src="https://github.com/user-attachments/assets/0de34109-3129-4bec-a481-ad618ecf21a2" />

# OUTPUT: 


# RESULT: 

Thus design of low pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND STOP FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.
