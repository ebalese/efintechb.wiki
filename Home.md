# Welcome to the efintechb wiki!

## Link to Generated Images and Charts

Used the OCI (Open Container Initiative) image format standard to handle better images and charts together 

https://hub.docker.com/repositories/balese

Used ngrok for certificate handling and external connections as the solution is running on a personal Kubernetes cluster before moving to Azure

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

Created two namespaces (lbsite-tst, lbsite-prd) that should be placed in different Kubernetes clusters

<img width="1216" height="645" alt="image" src="https://github.com/user-attachments/assets/98fe7089-355e-468c-9d2d-39e86072e4a6" />


## TST Environment Configuration

Any approved PR for TST:

      image: balese/device-registration-api@sha256:50098f5df7ae5515d2003f8002db92cd49c28aa5cc978994dace1659dc252f76
      imagePullPolicy: Always 
      name: deviceregapi

      image:balese/statistics-api@sha256:6792a1a2798f45145389e1d045894ca8ebad054650220e1e3f6cdd845b0302fe
      imagePullPolicy: Always
      name: statisticsapi

Application and database running in Kubernetes, there is no high availability enabled

<img width="702" height="94" alt="image" src="https://github.com/user-attachments/assets/47fc0927-94aa-4f3a-b0ac-3b59aa619853" />

### ArgoCD GitOps deployment

<img width="1434" height="1165" alt="image" src="https://github.com/user-attachments/assets/46fe330c-2509-4b1b-88a7-8619e6441b2a" />


## PRD Environment Configuration

Application and database running in Kubernetes, with high availability HA

<img width="702" height="170" alt="image" src="https://github.com/user-attachments/assets/17896863-392e-4499-aa51-5139e8117877" />

### ArgoCD GitOps deployment

Only releases for PRD: 

      image: balese/device-registration-api:v0.1.4
      imagePullPolicy: Always
      name: deviceregapi

      image: balese/statistics-api:v0.1.4
      imagePullPolicy: Always
      name: statisticsapi

<img width="1442" height="1196" alt="image" src="https://github.com/user-attachments/assets/2795252f-4101-4c18-b63a-ebb79be767c4" />


