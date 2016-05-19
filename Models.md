> [Wiki](Home) ▸ **Models**

**flink-htm** learns patterns in streaming data by applying an application-supplied HTM model.  The **HTM.java** library, which provides the implementation of HTM used by **flink-htm**, provides a [Network API](https://github.com/numenta/htm.java/wiki/NAPI-In-Depth-Component-Overview) with which to define the model.

See the [HTM.java API Documentation](http://numenta.org/docs/htm.java/) for more information.

### Network Factory
The `learn` operator on DataStream expects a `NetworkFactory` instance to create `Network` instances as needed.  When applied to a normal 'DataStream', a single network instance is created.  When applied to a `KeyedStream`, a separate network instance is created for each key.
