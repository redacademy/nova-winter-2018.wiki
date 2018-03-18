## [react-native-video](https://github.com/react-native-community/react-native-video)
- Provides a `<Video />` component
- Needs a direct reference to a file - this may be tricky/impossible with YouTube
- Can do a callback when loading begins or ends, or buffering begins, or playback finishes
- 👎 Seems to need to load/buffer the entire video before playing

### [react-native-video-controls](https://github.com/itsnubix/react-native-video-controls)
- Provides a `<VideoPlayer />` component that add a GUI on top of react-native-video
- Provides an `onEnd` callback
- 👎 Has no documentation on styling, so God know how to make it looks nice

### [react-native-video-player](https://github.com/cornedor/react-native-video-player)
- Provides a `<VideoPlayer />` component that add a GUI on top of react-native-video
- Works with Vimeo
- 👎 No callback for when playback finishes

## [react-native-youtube](https://github.com/inProgress-team/react-native-youtube)
- Provides a `<YouTube />` component
- Takes in the YouTube video ID
- requires YouTube developer API Key
- Has known limitations with Android
- Does not provide a callback when playback finishes
- Provides a standalone player onto which you can chain a .then; might be possible to do something when watching is completed, but does not conform to YouTube Terms of Use. Not that if that will make it flakey.
- example app available for testing

## [react-native-youtube-player](https://github.com/eaceto/react-native-youtube-player)
- Use by calling a YoutubePlayer function
- Documentation links don't work so I don't know if it has any useful features

## [react-native-vimeo](https://github.com/Myagi/react-native-vimeo)
- Provides a `<Vimeo />` component
- Takes in the Vimeo video ID
- Provides an onFinish callback when playback finishes

## [WebView](https://facebook.github.io/react-native/docs/webview.html)
- Renders web content in a native view
- Cannot be used to access Vimeo/YT player APIs