
## Imports

#### Scala
```
import org.apache.flink.streaming.api.scala._
import org.numenta.nupic.encoders.scala._
import org.numenta.nupic.flink.streaming.api.scala._
```

## HTM Networks
See the HTM.java documentation ([Network](http://numenta.org/docs/htm.java/org/numenta/nupic/network/Network.html)) for more information.

## DataStream Transformations
**flink-htm** provides transformations of Flink DataStreams for online learning with HTM.

### `Learn`
_DataStream → HTMStream_

Processes each input element with an HTM model to produce an inference element.   

The learn function accepts a network specification as described in the next section.

### `Learn`
_KeyedStream → HTMStream_

Processes each input element of a keyed data stream with a separate HTM model for each key.

### `Select`
_HTMStream → DataStream_

Transforms each inference produced by the HTMStream.  For each input element, each corresponding inference contains:
- an anomaly score for that input, and
- results computed by the algorithms contained in the configured HTM network, typically prediction data.

**Statefulness**: Keep in mind that predictions relate to future inputs.  To compare a predicted value to an actual value, a stateful function is needed to store the prediction.   See [Working with State](https://ci.apache.org/projects/flink/flink-docs-release-1.0/apis/streaming/state.html) for more information.  The HotGym example [demonstrates](https://github.com/nupic-community/flink-htm/blob/088da9b94905eab022c901fb742d58ed19537862/flink-htm-examples/src/main/scala/org/numenta/nupic/flink/streaming/examples/hotgym/HotGym.scala#L77) how to use `mapWithState`
to correctly compare a predicted value with the actual value.

### `Reset`
_HTMStream → HTMStream_

Apply a reset function to the HTMStream to identify inputs that represent the start of a temporal sequence.   For example, given a stream with the repeating sequence `A,B,C,D,E`, apply a reset function that returns `true` whenever 'A' is encountered.

**Statefulness**:  Use a stateful reset function for complex sequences, such as when the _end_ of a sequence is easiest to identify.

## Event-Time Semantics

## Reliability