# Experimental-Stress-Analysis-Curves
# 2D Stress and Strain Rosette Analysis

Live app: <add your link here>

## Features
Stress transformation with a draggable Mohr's circle and rotated element; rectangular and delta rosettes with gauge diagram, principal directions and strain circle; one-click validation; glossary.

## Equations
Stress: σavg = (σx+σy)/2; R = √[((σx−σy)/2)² + τxy²]; σ1,2 = σavg ± R; θp1 = ½ atan2(2τxy, σx−σy); θp2 = θp1+90°; θs = θp1±45°; τmax = R.
σn = σavg + ((σx−σy)/2) cos2θ + τxy sin2θ; τn = −((σx−σy)/2) sin2θ + τxy cos2θ.

### Rosette derivation
Strain transformation: ε(θ) = εx cos²θ + εy sin²θ + γxy sinθ cosθ.

Rectangular: εa = ε(0) = εx; εc = ε(90) = εy; εb = ε(45) = (εx+εy+γxy)/2, so γxy = 2εb−εa−εc.

Delta: εa = εx; εb = ε(60) = εx/4 + 3εy/4 + √3γxy/4; εc = ε(120) = εx/4 + 3εy/4 − √3γxy/4.
Adding εb and εc: εy = (2εb+2εc−εa)/3. Subtracting: γxy = 2(εb−εc)/√3.

Principal strains: ε1,2 = (εx+εy)/2 ± √[((εx−εy)/2)² + (γxy/2)²]; θp1 = ½ atan2(γxy, εx−εy).
Plane stress: σ1 = E(ε1+νε2)/(1−ν²); σ2 = E(ε2+νε1)/(1−ν²). With E in GPa and ε in µε, divide the product by 1000 to get MPa.

## Assumptions
Isotropic, linear elastic, homogeneous material; small strains; plane stress; no transverse sensitivity or temperature corrections for the gauges.

## Sign conventions and units
Stress MPa, strain µε, E GPa, angles degrees. Tension positive. Angles counterclockwise from +x. Positive τxy acts in +y on the +x face. γ is engineering shear strain.
Mohr's circle: σ (or ε) to the right, +τn (or +γ/2) DOWNWARD. A rotation θ on the element is then 2θ in the same direction on the circle. Point A = (σx, τxy), B = (σy, −τxy).
When R = 0 the principal direction is undefined.

## Hand calculations
1. σavg = 50; R = √(30²+30²) = 42.43; σ1,2 = 92.43, 7.57; θp1 = ½ atan2(60,60) = 22.50°. At 30°: σn = 50+30(0.5)+30(0.8660) = 90.98; τn = −30(0.8660)+30(0.5) = −10.98.
2. σavg = 10; half difference −50; R = √(2500+625) = 55.90; σ1,2 = 65.90, −45.90; θp1 = ½ atan2(−50,−100) = −76.72°. At 45°: σn = 10+0−25 = −15.00; τn = 50+0 = 50.00.
3. εx = 500; εy = −100; γxy = 800−500+100 = 400. Mean 200; R = √(300²+200²) = 360.56; ε1,2 = 560.56, −160.56; θp1 = ½ atan2(400,600) = 16.85°. E/(1−ν²) = 219.780 GPa; σ1 = 219.780(560.56−48.17)/1000 = 112.61; σ2 = 219.780(−160.56+168.17)/1000 = 1.67.
4. εx = 600; εy = (200−400−600)/3 = −266.67; γxy = 2(300)/√3 = 346.41. Mean 166.67; R = √(433.33²+173.21²) = 466.67; ε1,2 = 633.33, −300.00; θp1 = ½ atan2(346.41,866.67) = 10.89°. E/(1−ν²) = 78.555 GPa; σ1 = 78.555(633.33−99.00)/1000 = 41.97; σ2 = 78.555(−300+209.00)/1000 = −7.15.

## Run and deploy
Run locally: open `site/index.html` in a modern browser. The static site files are in `site/`; configure your hosting platform to publish that directory. GitHub Pages branch-based publishing only supports the repository root or `/docs`, so publishing from `site/` requires a Pages workflow configured to upload `site/`.

## Validation results
Computed by running the app's calculation functions.

### Case 1: 2D stress
Inputs: σx 80, σy 20, τxy 30 MPa, θ 30°

| Quantity | Expected | Computed | Abs diff | Result |
|---|---|---|---|---|
| σ1 (MPa) | 92.430 | 92.426 | 0.0036 | PASS |
| σ2 (MPa) | 7.570 | 7.574 | 0.0036 | PASS |
| θp (°) | 22.500 | 22.500 | 0.0000 | PASS |
| R = τmax (MPa) | 42.430 | 42.426 | 0.0036 | PASS |
| σn (MPa) | 90.980 | 90.981 | 0.0008 | PASS |
| τn (MPa) | -10.980 | -10.981 | 0.0008 | PASS |

### Case 2: 2D stress
Inputs: σx -40, σy 60, τxy -25 MPa, θ 45°

| Quantity | Expected | Computed | Abs diff | Result |
|---|---|---|---|---|
| σ1 (MPa) | 65.900 | 65.902 | 0.0017 | PASS |
| σ2 (MPa) | -45.900 | -45.902 | 0.0017 | PASS |
| θp (°) | -76.720 | -76.717 | 0.0025 | PASS |
| R = τmax (MPa) | 55.900 | 55.902 | 0.0017 | PASS |
| σn (MPa) | -15.000 | -15.000 | 0.0000 | PASS |
| τn (MPa) | 50.000 | 50.000 | 0.0000 | PASS |

### Case 3: rectangular rosette
Inputs: εa 500, εb 400, εc -100 µε; E 200 GPa; ν 0.3

| Quantity | Expected | Computed | Abs diff | Result |
|---|---|---|---|---|
| εx (µε) | 500.000 | 500.000 | 0.0000 | PASS |
| εy (µε) | -100.000 | -100.000 | 0.0000 | PASS |
| γxy (µε) | 400.000 | 400.000 | 0.0000 | PASS |
| ε1 (µε) | 560.560 | 560.555 | 0.0049 | PASS |
| ε2 (µε) | -160.560 | -160.555 | 0.0049 | PASS |
| θp (°) | 16.850 | 16.845 | 0.0050 | PASS |
| σ1 (MPa) | 112.610 | 112.613 | 0.0029 | PASS |
| σ2 (MPa) | 1.670 | 1.673 | 0.0028 | PASS |

### Case 4: delta rosette
Inputs: εa 600, εb 100, εc -200 µε; E 70 GPa; ν 0.33

| Quantity | Expected | Computed | Abs diff | Result |
|---|---|---|---|---|
| εx (µε) | 600.000 | 600.000 | 0.0000 | PASS |
| εy (µε) | -266.670 | -266.667 | 0.0033 | PASS |
| γxy (µε) | 346.410 | 346.410 | 0.0002 | PASS |
| ε1 (µε) | 633.330 | 633.333 | 0.0033 | PASS |
| ε2 (µε) | -300.000 | -300.000 | 0.0000 | PASS |
| θp (°) | 10.890 | 10.893 | 0.0034 | PASS |
| σ1 (MPa) | 41.970 | 41.974 | 0.0043 | PASS |
| σ2 (MPa) | -7.150 | -7.148 | 0.0015 | PASS |
