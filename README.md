# Radar-Range-Equation
# EXP NO:10	EVALUATION OF RADAR RANGE 
# AIM

To calculate the maximum range of a radar system and plot transmission power and reciever power with respect to range(R) using the Radar Range Equation and verify the results through Scilab programming.

# THEORY

The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum distance at which a radar system can detect a target.

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/6e63535f-a36a-42bd-a05e-afb65c582890" />



$$
P_t = \frac{P_r (4\pi)^3 R^4}
{G^2 \lambda^2 \sigma}
$$

$$
P_r = \frac{P_t G^2 \lambda^2 \sigma}
{(4\pi)^3 R^4}
$$




**Where:**

- (R\_{max}) = Maximum range of the radar (m)
- (P_t) = Transmitted power (W)
- (G_t) = Transmitter gain (linear)
- (G_r) = Receiver gain (linear)
- (\lambda) = Wavelength of the radar signal (m)
- (\sigma) = Radar cross-section of the target (m²)
- (P\_{min}) = Minimum detectable power (W)

The wavelength is calculated using:

$$
\lambda = \frac{c}{f}
$$

Where:

- (c) = Speed of light ((3\times10^8) m/s)
- (f) = Operating frequency (Hz)

# ALGORITHM

1. Start the program.
2. Initialize the required parameters:
   - Speed of light (\(c=3\times10^8\) m/s)
   - Antenna gain (\(G\))
   - Radar cross-section (\(\sigma\))
   - Wavelength (\(\lambda\))
   - Reference received power (\(P_r\))
   - Transmitted power (\(P_t\))
3. Calculate the wavelength using:

$$
\lambda=\frac{c}{f}
$$

4. Define the range values from 100 m to 10,000 m.
5. Create the first function to calculate transmitted power (\(P_t\)) for different range values using:
$$
P_t=\frac{P_r(4\pi)^3R^4}{G^2\lambda^2\sigma}
$$

6. Create the second function to calculate received power (\(P_r\)) for different range values using:

$$
P_r=\frac{P_tG^2\lambda^2\sigma}{(4\pi)^3R^4}
$$

7. Calculate the transmitted power and received power for all range values.
8. Convert the calculated power values into decibels using:

$$
P(dB)=10\log_{10}(P)
$$

9. Plot the transmitted power versus range graph.
10. Plot the received power versus range graph using separate subplots.
11. Display both graphs with appropriate axis labels and titles.
12. Stop the program.

# PROCEDURE

1. **Set Up the Scilab Environment:** Ensure that Scilab is installed on the system.

2. **Open Scilab:** Launch the Scilab application and open the SciNotes editor.

3. **Initialize Parameters:** Define the radar parameters, including transmitted power, received power, antenna gain, wavelength, radar cross-section, and operating frequency.

4. **Define the Range:** Generate a range vector from 100 m to 10,000 m with suitable intervals.

5. **Create the First Function:** Implement a Scilab function to calculate the transmitted power (\(P_t\)) at different target distances using the Radar Range Equation.

6. **Create the Second Function:** Implement another Scilab function to calculate the received power (\(P_r\)) at different target distances.

7. **Calculate Power Values:** Execute both functions using the defined range vector to obtain the corresponding transmitted and received power values.

8. **Convert Power into Decibels:** Convert both power values into dB using the logarithmic expression.

9. **Plot the Graphs:** Use the subplot command to display two graphs:
   - Transmitted Power (\(P_t\)) versus Range (\(R\)).
   - Received Power (\(P_r\)) versus Range (\(R\)).

10. **Execute and Verify:** Run the Scilab program and observe the variation of transmitted and received power with respect to radar range.

# SCILAB PROGRAM

```

clc;
clear;
clf;

G = 10;
lambda = 0.03;
sigma = 1;
R = 100:100:10000;

function Pt_dB = transmitted_power(Pr, G, lambda, sigma, R)
    Pt = (Pr * (4 * %pi)^3 .* R.^4) ./ (G^2 * lambda^2 * sigma);
    Pt_dB = 10 * log10(Pt);
endfunction

function Pr_dB = received_power(Pt, G, lambda, sigma, R)
    Pr = (Pt * G^2 * lambda^2 * sigma) ./ ((4 * %pi)^3 .* R.^4);
    Pr_dB = 10 * log10(Pr);
endfunction


Pr_fixed = 1e-12;
Pt_fixed = 1000;

Pt_dB = transmitted_power(Pr_fixed, G, lambda, sigma, R);

Pr_dB = received_power(Pt_fixed, G, lambda, sigma, R);

subplot(2,1,1);
plot(R, Pt_dB);
xlabel("Range (m)");
ylabel("Pt (dBW)");
title("Transmitted Power vs Range");
xgrid();

subplot(2,1,2);
plot(R, Pr_dB);
xlabel("Range (m)");
ylabel("Pr (dBW)");
title("Received Power vs Range");
xgrid();



```

# TABULATION

<img width="3438" height="2042" alt="IMG_20261207_160019_edit_568388880941915 jpg" src="https://github.com/user-attachments/assets/f0facf80-abb7-4769-8575-db6a040adaf6" />



# OUTPUT
<img width="1365" height="720" alt="EXP-8_OUT" src="https://github.com/user-attachments/assets/0687ac43-be7a-4418-9717-dedfdfea158d" />


# RESULT

Thus, the maximum range of a radar system was calculated successfully using the Radar Range Equation and verified through a Scilab program.
