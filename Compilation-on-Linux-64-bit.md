Navigate to the folder where the "handerls_drive.go" is using a terminal.

go get github.com/prasmussen/gdrive

GOOS=linux

GOARCH=amd64

go build -ldflags '-w -s'
