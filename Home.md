# Welcome to the efintechb wiki!

## Link to Generated Images and Charts

Used the OCI (Open Container Initiative) image format standard to handle better images and charts together 

https://hub.docker.com/repositories/balese

## Test Results

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl -X POST "https://74efa0071e27.ngrok-free.app/Log/auth" \
  -H "Content-Type: application/json" \
  -d '{"userKey":"user123","deviceType":"iOS"}'
{"statusCode":200,"message":"success"}
`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl "https://74efa0071e27.ngrok-free.app/Log/auth/statistics?deviceType=iOS"
{"deviceType":"iOS","count":1}
`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl -X POST "https://74efa0071e27.ngrok-free.app/Log/auth" \
  -H "Content-Type: application/json" \
  -d '{"userKey":"user456","deviceType":"Android"}'
{"statusCode":200,"message":"success"}
`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl "https://74efa0071e27.ngrok-free.app/Log/auth/statistics?deviceType=Android"
{"deviceType":"Android","count":1}
`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl "https://74efa0071e27.ngrok-free.app/Log/auth/statistics?deviceType=Watch"
{"deviceType":"Watch","count":0}
`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ curl "https://74efa0071e27.ngrok-free.app/Log/auth/statistics?deviceType=Xbox"
{"deviceType":"Xbox","count":-1}`

`AzureAD+ErwinBalestriniEnriq@DESKTOP-RJPU9RA MINGW64 ~/sourceCode/efintechb (main)
$ for i in {1..5}; do
  curl -X POST "https://74efa0071e27.ngrok-free.app/Log/auth" \
    -H "Content-Type: application/json" \
    -d "{\"userKey\":\"user$i\",\"deviceType\":\"iOS\"}"
done
{"statusCode":200,"message":"success"}{"statusCode":200,"message":"success"}{"statusCode":200,"message":"success"}{"statusCode":200,"message":"success"}{"statusCode":200,"message":"success"}`

## Deployments

<img width="1216" height="645" alt="image" src="https://github.com/user-attachments/assets/98fe7089-355e-468c-9d2d-39e86072e4a6" />


## TST Environment Configuration

Application and database running in Kubernetes, there is no high availability

<img width="702" height="94" alt="image" src="https://github.com/user-attachments/assets/47fc0927-94aa-4f3a-b0ac-3b59aa619853" />

### ArgoCD GitOps deployment

<img width="1434" height="1165" alt="image" src="https://github.com/user-attachments/assets/46fe330c-2509-4b1b-88a7-8619e6441b2a" />


## PRD Environment Configuration

Application and database running in Kubernetes, with high availability

<img width="702" height="170" alt="image" src="https://github.com/user-attachments/assets/17896863-392e-4499-aa51-5139e8117877" />

### ArgoCD GitOps deployment

<img width="1442" height="1196" alt="image" src="https://github.com/user-attachments/assets/2795252f-4101-4c18-b63a-ebb79be767c4" />


