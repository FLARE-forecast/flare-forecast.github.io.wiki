# Description  
GitHub Actions is a **CI/CD tool** in GitHub that automates workflows such as **building, testing, and deploying** code directly from your repository.  

In our case, several workflows are formed as GitHub Actions:  
1. **Monitoring** the GitHub repository branches to check for any **delays** in pushing the data and logs.  
2. **Checking sensor data** to verify if the data **format is correct**.  
3. **Preprocessing** the observational **sensor data for QA/QC**.  
4. **Running** the **water quality FLARE forecasts** on a **daily basis**.  
5. **Sending daily forecast results**, sensor check graphs, and other insights to **stakeholders via email**.  

---

# Setup and Configuration

## GitHub Actions Currently in Action  

### GitHub Monitor  
[GitHub Monitor Action](https://github.com/FLARE-forecast/FCRE-data/blob/main/.github/workflows/github-monitor-fcre-metstation-data.yml)  

### Generate Graphs  
[Generate Graphs Action](https://github.com/FLARE-forecast/FCRE-data/blob/main/.github/workflows/wvwa-generate-graphs.yml)  

### EddyFlux QA/QC  
[EddyFlux QA/QC Action](https://github.com/FLARE-forecast/FCRE-data/blob/main/.github/workflows/fcre-eddyflux-qaqc-daily.yml)  

### Data QA/QC  
[Data QA/QC Action](https://github.com/FLARE-forecast/FCRE-data/blob/fcre-metstation-data/.github/workflows/fcre-metstation-qaqc.yml)  

### Send Daily Email  
[Send Daily Email Action](https://github.com/FLARE-forecast/Github-Actions-send-email)  

---

# Maintenance and Troubleshooting  

## No Daily Email  
A **GitHub Action** is responsible for **sending daily emails**:  
[Send Email GitHub Action](https://github.com/FLARE-forecast/Github-Actions-send-email)  

Currently, there are **two separate daily emails** for **FCR** and **SUNP**, each with its own **config file** and **separate GitHub Action**:

### FCR Email  
- **Action**: [Send Email FCR](https://github.com/FLARE-forecast/Github-Actions-send-email/blob/main/.github/workflows/send-email-fcre.yml)  
- **Config**: [FCR Config File](https://github.com/FLARE-forecast/Github-Actions-send-email/blob/main/config-fcre.yml)  

### SUNP Email  
- **Action**: [Send Email SUNP](https://github.com/FLARE-forecast/Github-Actions-send-email/blob/main/.github/workflows/send-email-sunp.yml)  
- **Config**: [SUNP Config File](https://github.com/FLARE-forecast/Github-Actions-send-email/blob/main/config-sunp.yml)  
