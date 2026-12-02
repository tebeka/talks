.PHONY: vet build install

default:
	$(error pick a target)

# "go vet ./..." from the project root skips directories starting with "."
vet:
	go vet ./taxi

# Static binary, no runtime needed
build:
	CGO_ENABLED=0 go build -o bin/taxi ./taxi

install:
	go install ./taxi
