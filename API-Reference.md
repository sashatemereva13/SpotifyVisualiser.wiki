# API Reference

## Upload track
POST /upload/upload
Form-data: file=<audio file>

## List tracks
GET /tracks

## Get track
GET /tracks/:id

## Run analysis
POST /analysis/:trackId

## Get latest analysis
GET /analysis/:trackId
