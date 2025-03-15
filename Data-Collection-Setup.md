# LoRaWAN Configuration (The Things Network)

# InfluxDB

Mostly, follow instructions here: https://www.thethingsindustries.com/docs/integrations/cloud-integrations/influxdb-cloud/

1. Create a bucket
1. `+ Add Data` > `Configure Telegraf Agent`
1. Select MQTT Consumer (instead of System as it says in the tutorial.
1. In the TTN Dashbaord, go to the Integrations > MQTT and generate an API key and copy that, the username, and the web address into the configuration.

# Telegraf

# Grafana