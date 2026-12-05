# 1pps_flasher
flash device using pps signal and NMEA data of a GPS module for purpose of time stamping astronomical videos

download via Windows PowerShell: 
Invoke-WebRequest -Uri https://github.com/leontodon1/1pps_flasher/archive/refs/heads/main.zip -OutFile 1pps_flasher.zip

CONTENT:

/docs

  manual, evaluation description files and detailed DIY instruction (pdf and md) in english and german language
  
  MacroDroid_DE/EN.pdf    - instructions for using the MacroDroid App to automate the Seestar S50 
  
  S50_debayer_flipV.pof   - settings for PIPP to convert Seestar S50 avi file (RAW mode!) before extraction of light curve
  
  flash_evaluation.zip    - xls file to calculate the time stamp of flashes derived from light curve via "white tag" using PyMovie/PyOTE
  
  260922_Vortrag_SSW.pdf  - presentation at Heppenheim Starkenburg observatory 2026
  
  speech_BjKa_ESOP45.pdf  - presentation at ESOP 45 at Toulouse in August 2026 
  
/firmware

file to flash on a Arduino nano

Arduino IDE needs to be installed, flashing via USB cable


/hardware

EAGLE files for PCB design of the interconnect circuit board
