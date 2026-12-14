## AgroGuide AI
## Project Title: Soil pH and Weather-Based Decision Support System for Oilseed Crop Selection

## Name: Srisha M
## Reg no : 212224040328

## Aim : 
To develop a soil pH and weather-based decision-support system that identifies the most suitable oilseed crop based on soil pH, temperature, rainfall, and humidity.

## Description
Agriculture plays an important role in food production and economic development. Selecting a suitable crop based on soil and weather conditions is essential for better agricultural planning.

AgroGuide AI is a decision-support prototype designed to help farmers select suitable oilseed crops based on field conditions. The system accepts soil pH, average temperature, seasonal rainfall, and relative humidity as input parameters.

It compares the entered conditions with the suitable ranges of four oilseed crops: Groundnut, Sesame, Sunflower, and Mustard. A rule-based suitability scoring method is used to calculate scores for each crop. The scores are converted into percentages and compared to identify the most suitable crop.

The system provides the recommended crop, suitability percentages for all four crops, and basic crop information through a user-friendly web interface and Android application.

## Requirements

i) Hardware Requirements
Computer / Laptop
Android Mobile Phone
Wi-Fi Connection
Minimum 8 GB RAM recommended

ii) Software Requirements
Android Studio
HTML
CSS
JavaScript
Android WebView
Git and GitHub
Web Browser

## System Architecture

<img width="1950" height="994" alt="740252316-2a212193-8284-4fbe-bd89-f6a20ad0ae85" src="https://github.com/user-attachments/assets/8480c4e8-1fb2-496a-adc6-170eabd855f7" />

## Procedure
Step 1: Input Data Collection
The system collects important field parameters such as soil pH, average temperature, seasonal rainfall, and relative humidity. These values are entered manually by the user through the interface.

Step 2: Input Validation
The entered values are checked to ensure that all required parameters are provided and are valid numerical inputs. This helps prevent errors during crop suitability analysis.

Step 3: Crop Data Selection
The system considers four oilseed crops: Groundnut, Sesame, Sunflower, and Mustard. Each crop has predefined suitable ranges for soil pH, temperature, rainfall, and humidity.

Step 4: Crop Suitability Analysis
The entered field conditions are compared with the predefined suitable ranges of each crop. Matching conditions receive predefined scores based on the rule-based algorithm.

Step 5: Suitability Score Calculation
The scores obtained by each crop are added to calculate the total suitability score. The score is converted into a percentage to make crop comparison easier.

Step 6: Crop Comparison
The suitability percentages of Groundnut, Sesame, Sunflower, and Mustard are compared. The crop with the highest suitability score is selected as the recommended crop.

Step 7: Result Display
The system displays the best recommended crop, suitability percentages for all four crops, and basic crop information through the web interface.

Step 8: Android Integration and Testing
The web interface is integrated into an Android application using Android WebView. Android Studio Device Manager and Wireless Debugging are used to connect the mobile phone through Wi-Fi for testing.

## Algorithm Used
The project uses a Rule-Based Crop Suitability Algorithm.

Collect soil and weather parameters.
Validate the entered values.
Compare the values with suitable crop ranges.
Assign scores for matching conditions.
Calculate the total score for each crop.
Convert scores into percentages.
Compare all four crops.
Display the highest-scoring crop as the recommendation.

## Suitability Percentage Formula
```
Suitability Percentage =
(Crop Score / Maximum Score) × 100
```

## Implementation

# Frontend Development
HTML – Creates the structure of the web interface.
CSS – Provides styling and responsive design.
JavaScript – Performs input validation and crop suitability calculations.

# Android Implementation
Android Studio – Used for Android application development.
Android WebView – Displays the web interface inside the Android application.
Device Manager – Used to connect the mobile phone.
Wireless Debugging – Enables wireless testing through Wi-Fi.

## Output

# Sample Input

<img width="716" height="1401" alt="740252440-a596c98d-d009-4424-8066-f19b8f382107" src="https://github.com/user-attachments/assets/c28fa2fa-850a-4130-a38c-ef4df51cd474" />

# Crop Suitability Results

<img width="716" height="1319" alt="740252548-008f8fe1-2677-49a9-87b4-0b0249d2ae88" src="https://github.com/user-attachments/assets/5c22c176-0e3e-4deb-9a9e-8e204143ca57" />
Best Recommended Crop: Sesame – 71%

## Results

The AgroGuide AI decision-support prototype was successfully developed using HTML, CSS, and JavaScript and integrated into an Android application using Android WebView.

The system successfully accepts soil pH, temperature, rainfall, and humidity as input parameters. It compares the field conditions with the predefined requirements of Groundnut, Sesame, Sunflower, and Mustard.

The rule-based scoring algorithm calculates the suitability percentage for all four crops and identifies the crop with the highest score.

The system was tested on a mobile phone through Android Studio using wireless debugging.

## Conclusion

The Soil pH and Weather-Based Decision Support System for Oilseed Crop Selection provides a simple approach to crop selection based on soil and weather conditions. It helps users compare four oilseed crops and identify the most suitable option using rule-based suitability scoring.

## Future Work

1. Integrate real-time weather information.
2. Add soil sensors and IoT support.
3. Include more oilseed and other crops.
4. Develop an ML-based prediction model.
5. Add crop disease and yield prediction.
6. Provide regional language support.
7. Improve suitability analysis using real-world agricultural data.
8. Deploy the system as a cloud-based decision-support platform.

## References

[1] S. Rani et al., “Machine learning-based optimal crop selection system in smart agriculture,” Scientific Reports, vol. 13, Art. no. 15997, Sep. 2023. [Online]. Available: https://doi.org/10.1038/s41598-023-42356-y

[2] H. Afzal et al., “Incorporating soil information with machine learning for crop recommendation to improve agricultural output,” Scientific Reports, vol. 15, Art. no. 8560, 2025. [Online]. Available: https://doi.org/10.1038/s41598-025-88676-z

[3] B. Dey, J. Ferdous, and R. Ahmed, “Machine learning based recommendation of agricultural and horticultural crop farming in India under the regime of NPK, soil pH and three climatic variables,” Heliyon, vol. 10, Art. no. e25112, 2024. [Online]. Available: https://doi.org/10.1016/j.heliyon.2024.e25112

[4] T. Rajendran, “Data-driven crop recommendation from soil and climate parameters: A comparative machine-learning study,” International Journal of Agriculture and Animal Production, vol. 5, no. 2, pp. 71–80, 2025. [Online]. Available: https://doi.org/10.55529/ijaap.52.71.80

[5] “Sensor information-based crop recommendation system using machine learning for the fertile regions of Maharashtra,” Concurrency and Computation: Practice and Experience, vol. 35, no. 23, Art. no. e7774, 2023. [Online]. Available: https://doi.org/10.1002/cpe.7774

[6] F. Baraki, F. Hadgu, and G. Berhe, “Soil fertility management on sesame (Sesamum indicum L.) production in Northern Ethiopia: A review,” Heliyon, vol. 11, no. 2, Art. no. e41618, 2025. [Online]. Available: https://doi.org/10.1016/j.heliyon.2024.e41618

[7] K. Tanno, “Cultivation of sesame (Sesamum indicum L.); summary and speculation,” Japanese Journal of Crop Science, vol. 90, no. 2, pp. 125–141, 2021. [Online]. Available: https://doi.org/10.1626/jcs.90.125

[8] K. Pandian, P. Subramaniayan, and S. Chitraputhirapillai, “Effects of crop residue mulch and seedbed preparation methods on soil properties and rainfed groundnut production in Alfisols of semi-arid India,” Soil Use and Management, vol. 37, no. 3, pp. 479–493, 2021. [Online]. Available: https://doi.org/10.1111/sum.12622

[9] Y. Padmalatha, S. Ram Reddy, and Y. Yellamanda Reddy, “Influence of weather and soil moisture regimes on winter groundnut (Arachis hypogaea) productivity,” Indian Journal of Agronomy, vol. 46, no. 4, 2001. [Online]. Available: https://doi.org/10.59797/ija.v46i4.3335

[10] S. Saha, S. Banerjee, and F. Rahman, “Assessing the impact of temperature and rainfall on mustard yield through detrended production index,” MAUSAM, vol. 74, no. 4, pp. 921–928, Oct. 2023. [Online]. Available: https://doi.org/10.54302/mausam.v74i4.3446

[11] R. Singh, V. U. M. Rao, and D. Singh, “Agro-meteorology of Indian Brassicas,” MAUSAM, vol. 53, no. 1, pp. 57–62, Jan. 2002. [Online]. Available: https://doi.org/10.54302/mausam.v53i1.1619

[12] “GIS-AHP based approach in land evaluation and suitability assessment for sunflower (Helianthus annuus) production,” Cogent Food & Agriculture, 2024. [Online]. Available: https://doi.org/10.1080/23311932.2024.2309831

[13] Android Developers, “Build web apps in WebView.” [Online]. Available: https://developer.android.com/develop/ui/views/layout/webapps/webview

[14] Mozilla Developer Network, “HTML: HyperText Markup Language.” [Online]. Available: https://developer.mozilla.org/en-US/docs/Web/HTML

[15] Mozilla Developer Network, “JavaScript Guide.” [Online]. Available: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
