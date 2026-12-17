# Bring in a workflow made in the online designer

A workflow made in the online designer at designer.integrationsoup.com can be brought into Integration Soup on your computer, checked, started, and sent its first message, all from the **Workflows** page. Nothing is imported or started without your press.

## On an empty Workflows page

When the server has no workflows yet, an administrator sees a card on the **Workflows** page:

> **Made a workflow on designer.integrationsoup.com?**
> Get it from this browser, set what it needs, and start it.
> **Get my workflow** · **Open its file**

### Open its file

**Open its file** always works. It opens a file picker: choose the workflow file you saved from the online designer. It ends in `.hl7Workflow` and is usually in your **Downloads** folder. The workflow is imported stopped, and the **Workflows** page opens with it selected, ready for the [ready check](ready-check.md).

To use the file on another computer, copy it there and open it the same way.

### Get my workflow

**Get my workflow** reads the workflow the online designer kept in this same browser on this computer. Use it when you designed the workflow in the browser you are using. It opens a small window of the online designer for about a second. That window hands the workflow to the Integration Soup page on this computer and closes. The workflow is not uploaded anywhere.

The browser opens the small window only when you press the button. While it works, the card says "Getting your workflow from this browser…". Then:

- **The workflow arrives:** the page asks **Import this workflow?** (see below).
- **Nothing was waiting in this browser:** the card says so and offers **Choose the file** (the same picker as **Open its file**) and **Try again**. If you designed the workflow in another browser on this computer, open the Integration Soup page in that browser and press **Get my workflow** there.
- **Could not get your workflow from this browser:** the small window did not open, closed, could not make the workflow, or did not answer within 20 seconds (for example, with no internet connection or with pop-up windows blocked). The card offers **Choose the file** and **Try again**.

The same card, titled **Bring in the workflow you made online**, appears on the **Open a workflow** page (`/open-workflow`) when no workflow is waiting there. On that page, a file you choose is shown on **Import this workflow?** before it is imported, with "From the file" and its name.

Only an administrator can import a workflow. Anyone else sees "Only an administrator can import a workflow".

## Import this workflow?

Before a workflow from the online designer is imported, the **Import this workflow?** page shows:

- the workflow's name, and where it came from ("Sent by a web page in this browser." or "From the file" and its name), and the server it will be added to;
- its steps in the order they run, each with its name and what kind of step it is;
- a note when the workflow holds code, since code runs on this server once the workflow is started;
- "It arrives stopped. Nothing runs until you press Start."

Press **Import** to add it, or **Not now** to forget it and go to the **Workflows** page. If a workflow with the same id is already on the server and stopped, the page says that importing replaces it, and the button reads **Replace it**. If that workflow is running, or stopped but on a schedule, the page offers no import: stop it or turn its schedule off, then press **Check again**.

An imported workflow is never started by itself. After **Import**, the **Workflows** page opens with the workflow selected.

If the server still needs its license, its security setup, or a sign-in, those pages come first. The workflow waits in the browser tab, and an administrator returns to **Import this workflow?** when they are done.

## The four steps

A row of four steps follows the workflow you brought in until its first message has come through:

1. **Bring it in:** shown on the empty **Workflows** page, above the card.
2. **Check what it needs:** the workflow is stopped, and its [Before you start](ready-check.md) list has something to set, or has not answered yet.
3. **Start it:** the workflow is stopped, and the list says nothing is left to set. Press **Start**.
4. **First message:** the workflow is running and no message has come through yet.

Steps 2 to 4 appear at the top of the selected workflow's detail on the **Workflows** page. Steps already done are ticked.

The steps follow the workflow this browser imported, by **Import this workflow?** or by **Open its file** on the empty page. The browser keeps a note of it for this Integration Soup address and sends it nowhere, so another browser or person sees no steps. The note is forgotten once the first message has come through, when the workflow is no longer on that server, or when another workflow is brought in.

## Send it its first message

After you start the workflow, a card under the steps says how its first message gets in, read from the workflow's own receiver, and ends with "Waiting for the first message…".

| Receiver | The card says |
| --- | --- |
| TCP (MLLP), listening on every address | "It is listening on port N." **From this computer:** `localhost`, port N. **From another computer:** this computer's name, port N. **With HL7 Soup:** open a message and send it to that address and port (with TLS on, when the receiver uses TLS). Your network and firewall must allow connections from another computer. |
| TCP, listening on this computer only (`127.0.0.1`, `::1` or `localhost`) | **From this computer:** its address, port N, and the HL7 Soup line. "It takes messages from this computer only." |
| TCP, listening on one address of this computer | **Its address:** the address, port N, the HL7 Soup line, and the firewall line. |
| TCP, with a global variable in its address | "It is listening on port N, on the address its settings give." and the HL7 Soup line. |
| HTTP, on a port of its own | "Post a message to its address." **From this computer:** `http(s)://localhost:N/<service>/`. **From another computer:** `http(s)://<this computer's name>:N/<service>/`. The firewall line. |
| HTTP, on Integration Soup's own address | "Post a message to its address." **From this computer:** the console's own address followed by `/<service>/`. |
| Directory scanner | "Put a file in its folder." **Its folder:** the folder, and **Files named:** its file filter, when it has one. |
| Database receiver, timer | "It runs by itself." and "Waiting for its first run…". |
| Any other receiver | "Send it a message from your own system." |

The card never shows a password, a connection string, or a global variable's value, and it does not pick an IP address for you. The computer's name is the one the server's operating system reports. The card sends nothing and starts nothing.

If a message came in and failed, and none has come through, the card says "A message came in and failed. Its message log says why." The message logs under the card show the reason. Fix the cause and send another message.

When a message has come through, the card reads **The first message came through** and that the workflow is live, with **See the message** (the workflow's message logs) and **Open the designer**. The steps and the card stay until you leave the page or choose another workflow, and do not show again.

## See also

- [Before you start: the ready check](ready-check.md)
- [MLLP Receiver](../integration-workflows/receiver-activities/mllp-receiver.md)
- [HTTP Receiver](../integration-workflows/receiver-activities/http-receiver.md)
- [Directory Scan Receiver](../integration-workflows/receiver-activities/directory-scan-receiver.md)
