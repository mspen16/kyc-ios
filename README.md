# Selfie check for KYC in iOS

Matches a new customer's selfie against the ID photo at signup. This is the iOS version, written in Swift.

The user takes a selfie, we compare it with the document photo and store only the score.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
