To install the library, use the following command:

```shell
go get github.com/go-api-libs/remote-ok-jobs/pkg/remoteokjobs
```


### Example: Get Remote Jobs

```go
package main

import (
	"context"

	"github.com/go-api-libs/remote-ok-jobs/pkg/remoteokjobs"
)

func main() {
	c, err := remoteokjobs.NewClient()
	if err != nil {
		panic(err)
	}

	ctx := context.Background()
	jobs, err := c.GetJobs(ctx)
	if err != nil {
		panic(err)
	}

	// Use jobs slice
}

```
