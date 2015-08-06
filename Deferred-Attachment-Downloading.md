Since document attachments can be arbitrarily large, you may want to skip downloading them during a pull replication, both to speed up the replication and to save bandwidth. Then of course you need a way to download those attachment(s) later if they're needed locally.

>**NOTE:** Aug 2015: This feature isn't yet available in a release. It's likely to appear in version 1.2 but we're not guaranteeing it. The API is preliminary and subject to change.

## Skipping Attachments

To skip downloading attachments, set the `CBLReplication` property `downloadAttachments` to `NO` before starting the replication. This will cause this replicator to skip the content of all attachments.

```objc
CBLReplication* pull = [db createPullReplication: kRemoteURL];
pull.downloadAttachments = NO;
[pull start];
```

The _metadata_ of the attachments is still available via `CBLAttachment` objects (or the `_attachments` property), as usual. But if an attachment hasn't been downloaded, its `content` and `contentURL` properties, and the `openContentStream` method, will all return `nil`. To quickly check whether an attachment's content is available without reading or opening it, use the new boolean `contentAvailable` property.

```objc
CBLAttachment *att = [doc.currentRevision attachmentNamed: @"bigImage"];
UIImage* bigImage = nil;
if (att.contentAvailable) {
    bigImage = [UIImage imageWithData: att.content];
}
self.imageView.image = bigImage ? bigImage : kPlaceholderImage;
```

## Deferred Downloading

If you need the content of an attachment, you request it from the pull replication by calling its `-downloadAttachment:onProgress:` method. The second parameter is an (optional) callback block that will inform you how much has been downloaded, when the download is complete, or whether it's failed.

```objc
[pull downloadAttachment: att 
              onProgress: ^(uint64_t bytesRead, uint64_t contentLength, NSError* error) {
    if (error) {
        [self downloadFailed: att];
    } else if (bytesRead < contentLength) {
        progressView.progress = bytesRead / (float)contentLength;
    } else {
        [self downloadFinished: att];
    }
}];
```