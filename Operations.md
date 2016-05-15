
## HTM Streams

### Import the API/DSL
#### Scala
```
import org.apache.flink.streaming.api.scala._
import org.numenta.nupic.encoders.scala._
import org.numenta.nupic.flink.streaming.api.scala._
```

### Define an HTM Network
See the HTM.java documentation ([Network](http://numenta.org/docs/htm.java/org/numenta/nupic/network/Network.html)) for more information.

### Learn Function



### Select Function
The HTM stream emits one inference per input with:
- an anomaly score for that input, and
- results computed by the algorithms contained in the configured HTM network, including prediction data.

Apply a select function to process each inference as desired to produce a new data stream.

#### Statefulness
Keep in mind that predictions relate to future inputs.  To compare a predicted value to an actual value, a stateful function is needed to store the prediction.   See [Working with State](https://ci.apache.org/projects/flink/flink-docs-release-1.0/apis/streaming/state.html) for more information.  The HotGym example [demonstrates](https://github.com/nupic-community/flink-htm/blob/088da9b94905eab022c901fb742d58ed19537862/flink-htm-examples/src/main/scala/org/numenta/nupic/flink/streaming/examples/hotgym/HotGym.scala#L77) how to use `mapWithState`
to correctly compare a predicted value with the actual value.

### Reset Function
Apply a reset function to the HTM stream to identify inputs that represent the start of a temporal sequence.   For example, given a stream with the repeating sequence `A,B,C,D,E`, apply a reset function that returns `true` whenever 'A' is encountered.

*Stateful functions are supported*

## Event-Time

## Reliability
