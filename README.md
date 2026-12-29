# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 
<img width="1280" height="652" alt="image" src="https://github.com/user-attachments/assets/9e9c4f7f-75c8-46de-98a0-d563e1be24c4" />


# CALCULATION 
<img width="1039" height="1600" alt="image" src="https://github.com/user-attachments/assets/25cdfa15-2ebf-4d85-a9db-63feb7c0d7f5" />
<img width="1176" height="1600" alt="image" src="https://github.com/user-attachments/assets/43232712-9c8e-48a0-b9a5-7bc2d8dfe587" />


# MODEL GRAPH 

<img width="1599" height="1429" alt="image" src="https://github.com/user-attachments/assets/f67130ee-a6ea-4f6a-aa7b-d75786cd79a1" />

# RESULT
<img width="880" height="1280" alt="image" src="https://github.com/user-attachments/assets/d241af83-1c31-44f1-afe6-307d24f7e823" />

