# Introduction

Hi, in this blog post I am going to share how I have built a framework on Splunk to retrosearch on [MISP](https://www.misp-project.org/) indicators of compromise.

# Overview

The framework will run a series of scheduled searches to pull the IoC from MISP, search for potential indices, sourcetypes and timestamps in the Splunk TSIDX files (optional) and then searches in every tuple (index,sourcetype) to get the details.  

All results are written to a summary index.

![image](https://github.com/user-attachments/assets/5030a868-371c-4728-8604-6243ed4553a0)

# Preparation

## MISP42

First you need to install and configure MISP42 as explained here [Quick Start](./Quick-start)

