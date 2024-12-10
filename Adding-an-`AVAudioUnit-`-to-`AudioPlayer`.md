The `withEngine(_:)` function on `AudioPlayer` may be used to add an `AVAudioUnit` (such as [AVAudioUnitEQ](https://developer.apple.com/documentation/avfaudio/avaudiouniteq)) to the processing graph.

**Graph modifications may only be made between `playerNode` and `engine.mainMixerNode`.**

For example, you can add an equalizer such as [AVAudioUnitEQ](https://developer.apple.com/documentation/avfaudio/avaudiouniteq) to the processing graph with code similar to the following:

```swift
class MyPlayerController {
	let player: AudioPlayer
	var equalizer: AVAudioUnitEffect! = nil

	init() {
		player = AudioPlayer()

		// Insert 4-band equalizer between the player and main mixer nodes
		player.withEngine { engine in
			let mainMixer = engine.mainMixerNode
			guard let mainMixerInputConnectionPoint = engine.inputConnectionPoint(for: mainMixer, inputBus: 0) else {
				// Handle error
			}

			self.equalizer = AVAudioUnitEQ(numberOfBands: 4)
			guard self.equalizer != nil else {
				// Handle error
			}

			engine.attach(self.equalizer)

			engine.disconnectNodeInput(mainMixer, bus: 0)

			engine.connect(self.equalizer, to: mainMixer, format: nil)

			guard let mainMixerInputNode = mainMixerInputConnectionPoint.node else {
				// Handle error
			}

			engine.connect(mainMixerInputNode, to: self.equalizer, format: nil)
		}
	}
}
```

If might be necessary to insert a format converter `AVAudioUnit` (`kAudioUnitType_FormatConverter`) between  `mainMixerInputConnectionPoint.node` (typically this is the `playerNode`) and the equalizer if the equalizer does not support the `AudioPlayerNode`'s format, with particular attention to the bus format.

Further, after receipt of an `AVAudioEngineConfigurationChange` notification it will likely be necessary to disconnect and reconnect the nodes using a supported audio format:

```swift
func audioPlayerAVAudioEngineConfigurationChange(_ audioPlayer: AudioPlayer) {
	withEngine { engine in
		let mainMixer = engine.mainMixerNode
		guard let converterInputConnectionPoint = engine.inputConnectionPoint(for: self.converter, inputBus: 0) else {
			// Handle error
		}

		let mainMixerOutputFormat = mainMixer.outputFormat(forBus: 0)
		let converterInputFormat = self.converter.inputFormat(forBus: 0)

		engine.disconnectNodeInput(self.converter, bus: 0)
		engine.disconnectNodeInput(self.equalizer, bus: 0)
		engine.disconnectNodeInput(mainMixer, bus: 0)

		// Determine an appropriate bus format
		let busFormat = /* insert logic here */

		engine.connect(self.converter, to: self.equalizer, format: busFormat)
		engine.connect(self.equalizer, to: mainMixer, format: busFormat)

		if let converterInputNode = converterInputConnectionPoint.node {
			engine.connect(converterInputNode, to: self.converter, format: converterInputFormat)
		}
	}
}
```