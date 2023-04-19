[API description](https://specs-feup.github.io/clava/api/lara.vitishls.VitisHls.html)

Usage example for the Vitis HLS extension (`vitis_hls` must be in the system's path):

```javascript
laraImport("lara.vitishls.VitisHls");

// Construct the object
var vitis = new VitisHls();

// Compulsory parameter: top function
vitis.setTopFunction("foo");

// Optional parameters: platform part number and target clock (in nanoseconds)
vitis.setPlatform("xcvu5p-flva2104-1-e");
vitis.setClock(5);

// Multiple source files can be specified, one at a time
// If no source files are specified, it uses whatever is on the current AST
vitis.addSource("example.c");
vitis.addSource("utils.c");

// Now we can finally synthesize the code
// We can provide an optional boolean as an arg to toggle verbose 
// realtime output of Vitis HLS onscreen (default is true)
var success = vitis.synthesize();

if (success) {
    // XML synthesis report is converted into a cleaned-up JSON
    var report = vitis.getSynthesisReport();
    vitis.prettyPrintReport(report);
}
```

The generated report is returned as a JSON with this format:

```json
{
    "platform": "xcvu5p-flva2104-1-e",      // target platform
    "topFun": "foo",                        // top function
    "clockTarget": "5.00",                  // target clock frequency (Hz)
    "clockEstim": "3.650",                  // estimated clock frequency (Hz)
    "fmax": 273.972602739726,               // maximum clock frequency (Hz)
    "latencyWorst": "3651992",              // worst estimated latency (cycles)
    "latencyAvg": "3651992",                // average estimated latency (cycles)
    "latencyBest": "3651992",               // best estimated latency (cycles)
    "hasFixedLatency": true,                // if latency was successfully estimated
    "execTimeWorst": 0.013329770800000001,  // obtained from latencyWorst and estimated clock (s)
    "execTimeAvg": 0.013329770800000001,    // same
    "execTimeBest": 0.013329770800000001,   // same
    "FF": "31171",                          // # of Flip-flops
    "LUT": "48187",                         // # of Lookup Tables
    "BRAM": "4368",                         // # of Block RAMs
    "DSP": "23",                            // # of DSPs
    "availFF": "1201154",                   // # of available Flip-flops on the target
    "availLUT": "600577",                   // # of available Lookup Tables on the target
    "availBRAM": "2048",                    // # of available Block RAMs on the target
    "availDSP": "3474",                     // # of available DSPs on the target
    "perFF": 0.025950877239721136,          // % of Flip-flops used by the design (0 to 100)
    "perLUT": 0.08023450781498459,          // % of Lookup Tables used by the design (0 to 100)
    "perBRAM": 2.1328125,                   // % of Block RAMs used by the design (0 to 100)
    "perDSP": 0.006620610247553253          // % of DSPs used by the design (0 to 100)
}
```
