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



## TST Environment Configuration


## PRD Environment Configuration