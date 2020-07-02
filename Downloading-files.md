# Downloading files

## From a Skylink

```csharp
try {
    HttpContent response = await _skynetWebPortal.DownloadFile("AABFphGLnADQbFx3tXOQdtjKf0MvFzqZoDIqj_VaebkqcA");
} catch(HttpException e) {
    // handle unsuccessful (non-2XX) response
}
```

## From a Skypath

```csharp
try {
    HttpContent response = await _skynetWebPortal.DownloadFile("AABFphGLnADQbFx3tXOQdtjKf0MvFzqZoDIqj_VaebkqcA", "/foo/bar.jpg");
} catch(HttpException e) {
    // handle unsuccessful (non-2XX) response
}
```