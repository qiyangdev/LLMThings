# LLMThings

An iMessage sticker pack with 33 LLM memes from [fenxer/llm-things](https://github.com/fenxer/llm-things). Build it from source in Xcode using the native Sticker Pack Extension. There are no external dependencies.

<img alt="Coming weeks sticker" width="128" src="LLMThings%20StickerPackExtension/Stickers.xcstickers/Sticker%20Pack.stickerpack/coming-weeks.sticker/coming-weeks.png"> <img alt="Reset sticker" width="128" src="LLMThings%20StickerPackExtension/Stickers.xcstickers/Sticker%20Pack.stickerpack/reset.sticker/reset.png"> <img alt="Strawberry sticker" width="128" src="LLMThings%20StickerPackExtension/Stickers.xcstickers/Sticker%20Pack.stickerpack/strawberry.sticker/strawberry.png">

## Run in Xcode

1. Open `LLMThings.xcodeproj` in Xcode 27.2 or later.
2. Select the `LLMThings StickerPackExtension` scheme and an iPhone or iPad simulator running iOS or iPadOS 27.2 or later, then choose **Run**.
3. In a Messages conversation, tap **+ → Stickers** and select **LLMThings**.

To run on a physical device, select your development team under **Signing & Capabilities** for both targets. Set a unique bundle identifier for the app and use that identifier as the prefix for the extension’s identifier.

Use the following command to build for the simulator without code signing.

```sh
xcodebuild -project LLMThings.xcodeproj \
  -scheme 'LLMThings StickerPackExtension' \
  -destination 'generic/platform=iOS Simulator' \
  CODE_SIGNING_ALLOWED=NO build
```

## Add stickers

In Xcode, open `Stickers.xcstickers` → **Sticker Pack** and drag in transparent 408 × 408 PNGs under 500 KB. Reorder the stickers in the asset catalog. [Apple’s sticker pack documentation](https://developer.apple.com/documentation/messages/adding-your-sticker-packs-to-messages)

## License and credits

The Xcode project is under the [MIT License](LICENSE). The sticker artwork and the strawberry-based app icon come from [fenxer/llm-things](https://github.com/fenxer/llm-things/tree/4feefa95db4972cb06649f07182871343ae5bd4e). The [upstream MIT notice](LICENSE-llm-things.txt) is included in the app bundle and must accompany copies of that artwork.

The upstream license covers rights the author can grant. Third-party logos, characters, and imagery may require separate permission when redistributing the artwork, including in source archives.
