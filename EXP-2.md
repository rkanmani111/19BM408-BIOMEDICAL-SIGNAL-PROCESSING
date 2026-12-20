# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/5f3c4bc8-2454-477e-8a70-91529b365a13" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/f5fc5583-d490-4bc3-9ae4-e614a36e20a0" />



# OUTPUT GRAPH :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/f672389e-5f70-422a-950f-29f8a0844551" />
<img width="1103" height="1591" alt="image" src="https://github.com/user-attachments/assets/d2288007-ec9d-40ca-bbcc-d594ad4a9d39" />



# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



