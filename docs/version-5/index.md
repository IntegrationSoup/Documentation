# Version 5 beta: editor, workflow host, and first sign-in

Choose the product by what you need to do. The HL7 Soup editor and the Integration Soup workflow host are separate installations.

| I want to… | Use |
| --- | --- |
| Open and inspect messages in a desktop application | **HL7 Soup Desktop** for your platform. Its local editor backend is not a general-purpose workflow service. |
| Keep using the classic Windows editor | The **classic HL7 Soup Windows installer**. It has a separate installer identity from the newer desktop application. |
| Receive, transform, and send messages in background workflows | **Integration Soup** (also called **Integration Host**). Use its browser dashboard to choose a workflow and open the designer. |

The beta has separate packages for the Windows and Linux workflow host and for the desktop editor on Windows, Linux, and Apple-silicon macOS. A Mac desktop disk image installs the editor, **not** a Mac workflow host. Use the package for the product and platform you are testing; a desktop package may have a different version number from the host. This page describes the beta and is not a download announcement.

For local versus remote editor sessions, message filtering, highlighting, and validation, see [Working with messages in the HL7 Soup editor](message-editor.md).

## Install the desktop editor

- **Windows:** Use the desktop setup EXE if you are unsure whether Microsoft Edge WebView2 is installed. The EXE can install WebView2 and needs internet access if it is missing. The standalone desktop MSI expects WebView2 to be present. Neither package replaces the classic editor.
- **Linux:** Install the complete desktop DEB using the package manager so native dependencies are installed. For example, on Ubuntu, from the directory containing the package, run `sudo apt install ./HL7Soup-Desktop-Setup.deb`. Then launch HL7 Soup as the desktop user, not as root. The desktop package targets Ubuntu 24.04 or later with X11/XWayland; this is not a compatibility claim for every distribution.
- **macOS:** On an Apple-silicon Mac, open the desktop disk image, drag the app to **Applications**, and launch it from there. This does not install a system workflow service.

## Open the workflow host

1. On a new Windows host installation, open `http://localhost:22000` **on the host computer**. If the host already has an address configured, use that address, including its scheme and port. Do not replace an existing address with the clean-install default. On another machine, `localhost` points to that machine, not the host.
2. If **Set up security** appears, follow the options shown for that server. If it asks for a one-time setup or recovery code, use a code issued for that server. **Sign in** on an already configured server uses the methods its administrator has enabled.
3. Open **Integration Workflows** and choose the workflow you intend to edit. If you use multiple servers, check the selected server before changing a workflow.

### Where to find things

These routes are relative to your host's browser console; they are not public website links.

| Page | Route | Use it to |
| --- | --- | --- |
| Integration Workflows | `/integration-workflows` | Find workflows and open their designer. |
| Servers | `/server-overview` | Compare the workflows shown across servers. |
| Sign-in methods | `/sign-in-methods` | Configure administrator sign-in. Test the new method before turning off local access. |
| Activities and transformers | `/activities-and-transformers` | See what the selected server offers when adding a step. Hiding a choice from the designer is not the same as disconnecting its provider. |
| Certificates | `/certificates` | Administer certificates for the selected server. The server administrator controls access. |
| Global variables | `/global-variables` | Manage host-scoped settings used by workflows. See [Global Variables](../integration-workflows/reference/global-variables.md) for storage and cache behavior. |

Password and SSO buttons appear only if the server offers them. Client-certificate sign-in requires the configured certificate and an appropriate HTTPS connection. A one-time code is for the setup, access, or recovery flow that issued it, not a permanent password.

## Before moving a workflow to V5

- A saved **WCF/Web Service Receiver** is not a runnable V5 SOAP endpoint. See the [compatibility and migration note](../integration-workflows/receiver-activities/web-service-receiver.md). This limitation concerns the receiver, not the [Web Service Sender](../integration-workflows/sender-activities/web-service-sender.md).
- On a Linux host, an [HTTP Receiver](../integration-workflows/receiver-activities/http-receiver.md) cannot open its own HTTPS listener. Use the host's HTTPS service address if configured, or put an appropriate TLS proxy in front of its plain HTTP listener. A Windows-only OLE DB provider is also not an option on that host.
- For a [TLS MLLP sender](../integration-workflows/sender-activities/mllp-sender.md), the V5 host refuses a partner certificate that fails validation. Before switching from an older host, confirm the endpoint name and trust with your partner.
- The host running the workflow needs its [Extension Libraries](../integration-workflows/extension-libraries/version-5-deployment.md) and access to the resources those activities use. Installing the editor on your workstation does not install an extension on a remote host.
- For JSON bindings, use the [workflow path syntax](../integration-workflows/paths.md#json-paths). For example, `patient/name[1]/given` reads `given` from the first item in the `name` array.
