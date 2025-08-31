# Install & load packages
packages <- c("ggplot2", "dplyr")
lapply(packages, function(p) if (!require(p, character.only = TRUE)) install.packages(p))

library(ggplot2)
library(dplyr)

# ---- Simulate heart rate time series ----
set.seed(2025)
time <- 1:200
heart_rate <- 70 + rnorm(200, 0, 3)  # baseline around 70 bpm
heart_rate[c(50, 120, 180)] <- c(120, 45, 130)  # inject anomalies

data <- data.frame(Time = time, HeartRate = heart_rate)

# ---- Detect anomalies ----
threshold_high <- 110
threshold_low  <- 50

data <- data %>%
  mutate(
    Status = case_when(
      HeartRate > threshold_high ~ "High Anomaly",
      HeartRate < threshold_low  ~ "Low Anomaly",
      TRUE ~ "Normal"
    )
  )

# ---- Plot with anomalies highlighted ----
ggplot(data, aes(x = Time, y = HeartRate, color = Status)) +
  geom_line(color = "gray40") +
  geom_point(size = 3) +
  scale_color_manual(values = c("Normal" = "blue",
                                "High Anomaly" = "red",
                                "Low Anomaly" = "orange")) +
  labs(title = "Heart Rate Monitoring with Anomaly Detection",
       x = "Time (seconds)",
       y = "Heart Rate (bpm)") +
  theme_minimal()
# first-sim...
just testing
