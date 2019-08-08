```
GO111MODULE=on go get -u github.com/igm/sockjs-go@master
GO111MODULE=on go mod tidy
dep ensure -update github.com/igm/sockjs-go
```