To install the library, use the following command:

```shell
go get github.com/go-api-libs/remote-ok-jobs/pkg/remoteokjobs
```

### Example: Get Remote Jobs

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/remote-ok-jobs/pkg/remoteokjobs"
)

func main() {
	c, err := remoteokjobs.NewClient()
	if err != nil {
		panic(err)
	}

	jobs, err := c.GetJobs(context.Background())
	if err != nil {
		panic(err)
	}

	for _, job := range jobs[1:] { // the first holds the API's terms, not a job
		fmt.Println(job.Position, "at", job.Company, job.URL.String())
	}
}
```
