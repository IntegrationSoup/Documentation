# JavaScript limits

The JavaScript of a step runs apart from the rest of the server, with limits on its time and memory. A script that goes over a limit is stopped, and the step fails with a message that says which limit it was. A Trace on your server has the same limits as a real run.

These are the limits for the JavaScript of one step:

| What | Installed Integration Soup | Online designer |
| --- | --- | --- |
| One message or one variable | 1 million characters | 262,144 characters |
| All messages and variables together | 4 million characters | about 1 million characters |
| Reading or changing a part of a message, by its path or through its segments | 5,000 times | 256 times |
| Characters over all those times, where each one counts the whole message | about 268 million | about 4 million |
| Memory for everything that the script makes, also what it no longer needs | 2,000 MB | 16 MB |
| Memory that the script holds on to at one time | 64 MB | no separate limit |
| Running time | 4 seconds | 2 seconds |
| One search with a pattern (a regular expression) | 250 milliseconds | 50 milliseconds |
| Statements that the script may run | 1 million | 100,000 |

## Work with long messages

- **Read a long message once.** Take the text, such as `ReceivedHL7.Text`, work on that text, and set the result once. Each time you read a part by its path, the whole message counts again.
- **A message that is too long passes through unchanged** if the script does not read it. The step fails only when the script reads that message.
- **To use one value from a message over 1 million characters,** take it out in a row above the script, for example with **Set Variable**, and read the variable in the script.
- **XML is counted as Integration Soup writes it,** with line breaks and indents. An XML message that arrives on one line can count for much more than the size of its file.
