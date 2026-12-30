# opensubtitles-go

[![Go Reference](https://pkg.go.dev/badge/github.com/angelospk/opensubtitles-go.svg)](https://pkg.go.dev/github.com/angelospk/opensubtitles-go)
<a href="https://deepwiki.com/angelospk/opensubtitles-go"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>

Go client library for the OpenSubtitles REST API and the XML-RPC subtitle upload API.

## What it covers

- **REST API**: authentication (login/logout), subtitle search, download link retrieval, discover endpoints (latest, popular, featured), and utilities (formats, languages, user info).
- **XML-RPC Upload API**: separate `upload` package with MD5 login, movie hashing helpers, and duplicate-upload error handling.
- Typed request parameters and response structs.

## Requirements

- Go 1.22+ (see `go.mod`)
- An [OpenSubtitles API key](https://opensubtitles.stoplight.io/)
- An OpenSubtitles account (needed for login, downloads, and uploads)

## Installation

```bash
go get github.com/angelospk/opensubtitles-go
```

## Usage

### Client setup

```go
package main

import (
	"fmt"
	opensubtitles "github.com/angelospk/opensubtitles-go"
)

func main() {
	client, err := opensubtitles.NewClient(opensubtitles.Config{
		ApiKey:    "YOUR_API_KEY",
		UserAgent: "YourAppName/1.0", // leave empty to use the library default
	})
	if err != nil {
		fmt.Printf("error creating client: %v
", err)
		return
	}
	_ = client
}
```

### Login and logout

```go
loginResp, err := client.Login(context.Background(), opensubtitles.LoginRequest{
	Username: "YOUR_USERNAME",
	Password: "YOUR_PASSWORD",
})
if err != nil {
	// handle error
}
fmt.Printf("Logged in (token prefix: %s)
", loginResp.Token[:5])

// ... authenticated calls ...

if err := client.Logout(context.Background()); err != nil {
	// handle error
}
```

### Search subtitles

```go
imdbID := 1375666 // Inception
searchResp, err := client.SearchSubtitles(context.Background(), opensubtitles.SearchSubtitlesParams{
	IMDbID:    &imdbID,
	Languages: opensubtitles.String("en"),
})
if err != nil {
	// handle error
}

for _, sub := range searchResp.Data {
	fmt.Printf("ID: %s, Lang: %s, FileID: %d
",
		sub.ID, sub.Attributes.Language, sub.Attributes.Files[0].FileID)
}
```

### Request a download link

```go
// Requires prior Login
downloadResp, err := client.Download(context.Background(), opensubtitles.DownloadRequest{
	FileID: 1234567,
})
if err != nil {
	// handle error (e.g. quota exceeded)
}

fmt.Printf("Link: %s (remaining: %d)
", downloadResp.Link, downloadResp.Remaining)
// Fetch the actual subtitle file from downloadResp.Link with an HTTP client.
```

### Upload subtitles (XML-RPC)

Uploads use the legacy XML-RPC endpoint and its own MD5-password login flow:

```go
import (
	"crypto/md5"
	"encoding/hex"
	"fmt"
	"path/filepath"

	"github.com/angelospk/opensubtitles-go/upload"
)

uploader, err := upload.NewXmlRpcUploader()
if err != nil {
	// handle error
}
defer uploader.Close()

sum := md5.Sum([]byte("YOUR_PASSWORD"))
if err := uploader.Login("YOUR_USERNAME", hex.EncodeToString(sum[:]), "en", "YourAppName/1.0"); err != nil {
	// handle error
}
defer uploader.Logout()

subtitleURL, err := uploader.Upload(upload.UserUploadIntent{
	SubtitleFilePath: "/path/to/subtitle.srt",
	SubtitleFileName: filepath.Base("/path/to/subtitle.srt"),
	IMDBID:           "1375666",
	LanguageID:       "en",
	// Optional: provide VideoFilePath / VideoFileName for movie hash calculation
})
if err != nil {
	// handle error (e.g. upload.ErrUploadDuplicate)
}
fmt.Printf("Uploaded: %s
", subtitleURL)
```

## Examples

Runnable examples live under [`examples/`](./examples/):

- `examples/search/` - search by query, IMDb ID, or movie hash
- `examples/download/` - login and fetch a download link
- `examples/upload/` - full XML-RPC upload flow

```bash
cd examples/search
go mod init example.com/search   # once per example directory
go mod tidy
go run main.go
```

## License

MIT. See [LICENSE](./LICENSE).
