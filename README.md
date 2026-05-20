# MLOPS-hotel-reservation-project
Project contains a MLOPS structure for a hotel reservations prediction


Install google cloud CLI. O Dowload pode ser feito neste link 
[https://docs.cloud.google.com/sdk/docs/install-sdk?hl=pt-br#deb](https://docs.cloud.google.com/sdk/docs/install-sdk?hl=pt-br#deb)

Ou digite os comandos 

```sudo apt-get update```

```sudo apt-get install apt-transport-https ca-certificates gnupg curl```

após, execute o comando abaixo para versões Debian 9+ ou Ubuntu 18.04+: 
```curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg```

feito isso digite : 

```echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list```

atualize a CLI

```sudo apt-get update && sudo apt-get install google-cloud-cli```

para verificar se a instalação ocorreu com sucesso : 

```gcloud --version```

```
Google Cloud SDK 552.0.0
alpha 2026.01.09
beta 2026.01.09
bq 2.1.27
bundled-python3-unix 3.13.10
core 2026.01.09
gcloud-crc32c 1.0.0
gsutil 5.35
```