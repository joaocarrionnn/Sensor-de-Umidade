# 🌡️ Projeto: Leitura de Temperatura e Umidade com ESP32 e DHT11  

Este projeto utiliza o ESP32 e o sensor DHT11 para medir temperatura e umidade, exibindo os dados no Monitor Serial.  

## 🛠️ Componentes  
ESP32-WROOM32, sensor DHT11, protoboard, jumpers e cabo USB.  

## 🔌 Montagem  

ESP32 conectado na protoboard:  
![ESP32](img1.png)  

Sensor DHT11 adicionado:  
![DHT11](img2.png)  

Conexões realizadas com jumpers:  
![Conexão](img3.png)  
![Conexão2](img4.png)  

## 📚 Biblioteca  

Foi utilizada a biblioteca **Bonezegei_DHT11** instalada na Arduino IDE.  
![Biblioteca](img5.png)  

## 💻 Código  

O código realiza a leitura de temperatura em °C e umidade em %, exibindo os valores no Monitor Serial a cada 2 segundos.  

## ▶️ Uso  

Monte o circuito, selecione a placa ESP32 na Arduino IDE, faça o upload do código e abra o Monitor Serial em **115200 baud**.  
![Upload](img7.png)  

## 📊 Saída esperada  

Temperatura: 25.0°C   Umidade: 98%

Temperatura: 26.0°C   Umidade: 97%

Temperatura: 25.5°C   Umidade: 96%