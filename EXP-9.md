# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/0b7205f3-972c-4bb9-9b42-2fd88749f229" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/da0e525e-d586-4e4c-ab1a-7a04a19ac16d" />




# OUTPUT GRAPH :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/e8d9e861-7396-4c50-8e2a-62df437a72c7" />


# RESULT :
The FIR filter was designed using Hanning window.
