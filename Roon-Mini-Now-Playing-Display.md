Welcome to the RoonMiniDisplay wiki!

Hardware:

Raspberry Pi 4
Small SPI display

# Update system packages

    sudo apt update && sudo apt upgrade -y

# Install system dependencies

    sudo apt install -y python3-pip python3-venv git fonts-dejavu-core

# Enable SPI for the display

    sudo raspi-config nonint do_spi 0

# Reboot to enable SPI

    sudo reboot

# Create the project directory

    mkdir -p ~/roon-display
    cd ~/roon-display

# Create Python virtual environment

    python3 -m venv venv

# Activate virtual environment

    source venv/bin/activate

#Install required Python Packages

    pip install --upgrade pip
    pip install Pillow requests roonapi
    pip install adafruit-circuitpython-rgb-display
    pip install adafruit-blinka

# For SPI support

    pip install spidev

#Create configuration file

    sudo nano config.json

Paste the following code:

    {
        "roon_zone_name": "Living",
        "weather_city": "Paris",
        "weather_api_key": "",
        "update_interval": 5,
        "refresh_on_playing": true,
        "use_online_album_art": true,
        "musicbrainz_api": false,
        "display_width": 320,
        "display_height": 240,
        "reset_pin": 25,
        "dc_pin": 24,
        "cs_pin": 0,
        "text_color": [255, 255, 255],
        "background_color": [0, 0, 0]. 
    }

# Create run script

    cat > run-roon-display.sh << 'EOF'
    #!/bin/bash
    cd ~/roon-display
    source venv/bin/activate
    python3 roon_display.py
    EOF

#Create the main Python script

    sudo nano roon_display.py

Paste the code from roon_display.py on the code page

#Configure API Keys (Optional)

Edit config.json to add your weather API key (openweathermaps.org)

    nano config.json

# Run the display script

    ./run-roon-display.sh

# Or manually:

    cd ~/roon-display
    source venv/bin/activate
    python3 roon_display.py

When you run the script, don't forget to head over to your Roon app and Enable the Extension in the settings, otherwise you will not get any now playing information.

#Automated start at boot

    sudo usermod -a -G gpio,spi,i2c $USER

