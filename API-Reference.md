# TNSOTSubscriber
Wraps the logic tied to the native [OTSubscriber](https://tokbox.com/developer/sdks/ios/reference/Classes/OTSubscriber.html) object. Provides simplified access to the underlying event callbacks. 

| Method        | Description           |
| ------------- |-------------|
| subscribe(session, stream) | Subscribe to an existing session for the published stream. |
| unsubscribe(session) | Unsubscribe from a registered session. |
| cleanup | Destroys the subscriber and cleans up the view. |
| toggleVideo | Toggles the subscribe to video for the subscriber. |
| setVideoActive(state) | Sets the subscribe to video for the subscriber. |
| toggleAudio | Toggles to the subscribe to audio for the subscriber. |
| setAudioActive(state) | Sets the subscribe to audio for the subscriber. |
| subscriberEvents | Returns the read-only access to the observable [OTSubscriberKitDelegate](https://tokbox.com/developer/sdks/ios/reference/Protocols/OTSubscriberKitDelegate.html) event callbacks. | 