The integration of Daly2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

https://youtu.be/44vWgvT_wQc


**2. Daly2MQTT must be installed and MQTT must be configured.**
![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/69f46345-8cbe-42f4-8cad-253fe70b6003)
![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/ab4b21bc-165e-43c0-9a23-e7072516b8a8)


**3. There must be data in the WebUI.**

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/0187832d-3519-4345-9a91-1be729ddd52a)






# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/0187832d-3519-4345-9a91-1be729ddd52a)

**2. Go to Settings

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/d9b4440b-bcd1-4c74-a9c6-162ec3190f36)

**3. Go to Configure and click HA Discovery on

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/4e3eb596-0e10-4515-b3e0-cd590984c38f)

**4. Click Save settings, the ESP will do a reboot

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/d59387c0-05c5-4d4b-b7ba-d26d52124b56)


# Display in HomeAssistant


**1. As a device in MQTT list**


![4](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/f1279c9b-e5de-4b1a-a34b-9e52644412ae)



**2. The device itself**

![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/6ed34ef5-ebd0-4323-816e-677f47627838)
![image](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/4e4df65a-9c6b-429c-94df-afa572d82970)


**3. In the dashboard**

![7](https://github.com/Jarnsen/Home-Assistant-Config_Daly2MQTT/assets/15807572/099ed0c4-936b-43ed-a250-cca0ae1c7c39)


If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!

