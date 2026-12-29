# Version 5: the HL7 Soup editor, the Integration Soup beta, and first sign-in

Choose the product by what you need to do. The HL7 Soup editor and the Integration Soup host are separate installations. HL7 Soup 5.0 is a full release. Integration Soup 5 is a beta.

| Task | Product |
| --- | --- |
| Open and inspect messages in a desktop application | **HL7 Soup Desktop** for your platform. Use the Integration Soup host for background integrations. |
| Keep using the classic Windows editor | The **classic HL7 Soup Windows installer**. It has a separate installer identity from the newer desktop application. |
| Receive, transform, and send messages in the background | **Integration Soup** (formerly **Integration Host**). Use its browser dashboard to choose an integration and open the designer. |

Choose the package for your product and platform. The editor has Windows, Linux, and Apple-silicon macOS packages. The Mac disk image is for the editor only. The host has native Windows and Linux packages. The editor and the host may display different version numbers.

For local versus remote editor sessions, message filtering, highlighting, and validation, see [Working with messages in the HL7 Soup editor](message-editor.md). FHIR records and CDA documents open in windows of their own: see [HL7 Soup Inferno and HL7 Soup on Record](../hl7-soup/index.md).

To see a sender's outbound message while you edit its transformer rows, see [Transformers: the destination message beside the rows](transformers-destination-message.md).

To exchange records with an EHR or another FHIR server, see [FHIR in Integration Soup](../integration-workflows/fhir/index.md).

To bring in an integration you made in the online designer, see [Bring in an integration made in the online designer](get-my-workflow.md). Before an integration's first Start, the Integrations page checks what it needs from the server; see [Before you start: the ready check](ready-check.md).

## Install the desktop editor

- **Windows:** HL7 Soup Desktop is for 64-bit Windows 11. Use the desktop setup EXE if you are unsure whether Microsoft Edge WebView2 is installed. The EXE can install WebView2 and needs internet access if it is missing. The standalone desktop MSI expects WebView2 to be present. The classic editor keeps its own installation.
- **Linux:** Install the complete desktop DEB using the package manager so native dependencies are installed. For example, on Ubuntu, from the directory containing the package, run `sudo apt install ./package.deb`, replacing `package.deb` with the file you downloaded. Sign in with your regular desktop account to run the editor. The Linux desktop package needs Ubuntu 24.04 or later, or Debian 13 or later, with X11 or XWayland.
- **macOS:** On an Apple-silicon Mac with macOS 14 or later, open the desktop disk image, drag the app to **Applications**, and launch it from there.

## Open the Integration Soup host

1. On a new Windows host installation, open `http://localhost:22000` **on the host computer**. If the host already has an address configured, use that address, including its scheme and port. When connecting from another computer, use the host’s configured network address.
2. If **Set up security** appears, follow the options shown for that server. If it asks for a one-time setup or recovery code, use a code issued for that server. **Sign in** on an already configured server uses the methods its administrator has enabled.
3. Open **Integrations** and choose the integration you intend to edit. If you use multiple servers, check the selected server before changing an integration.

### Where to find things

Open these pages from your host’s browser console. The routes start at the host’s base address.

| Page | Route | Use it to |
| --- | --- | --- |
| Integrations | `/integration-workflows` | Find integrations and open them in the designer. |
| Servers | `/server-overview` | Compare the integrations shown across servers. |
| Sign-in methods | `/sign-in-methods` | Configure administrator sign-in. Test the new method before turning off local access. |
| Activities and transformers | `/activities-and-transformers` | See what the selected server offers when adding a step. Hide a choice to remove it from the list of new steps. Keep the provider connected if a saved integration uses it. |
| Certificates | `/certificates` | Administer certificates for the selected server. The server administrator controls access. |
| Global variables | `/global-variables` | Manage host-scoped settings used by integrations. See [Global Variables](../integration-workflows/reference/global-variables.md) for storage and cache behavior. |

Password and SSO buttons appear only if the server offers them. For client-certificate sign-in, open the host’s HTTPS address and present the certificate configured for your account. Use a one-time code only for the setup, access, or recovery flow that issued it.

## Before moving an integration to V5

- To keep a legacy **WCF/Web Service Receiver** endpoint, run it on Integration Host 4.0 and [forward messages to V5](../integration-workflows/receiver-activities/web-service-receiver.md). For outbound SOAP, see [Web Service Sender](../integration-workflows/sender-activities/web-service-sender.md).
- On Linux, an [HTTP Receiver](../integration-workflows/receiver-activities/http-receiver.md) configured for HTTPS on its own port fails to start. Use the HTTPS Integration Soup service address, or terminate TLS at a trusted proxy in front of a plain HTTP listener. Run integrations that depend on OLE DB on Windows.
- For a [TLS MLLP sender](../integration-workflows/sender-activities/mllp-sender.md), the V5 host refuses a partner certificate that fails validation. Before switching from an older host, confirm the endpoint name and trust with your partner.
- The host running the integration needs its [Extension Libraries](../integration-workflows/extension-libraries/version-5-deployment.md) and access to the resources those activities use. Install the extension on each host that runs the integration.
- For JSON bindings, use the [field path syntax](../integration-workflows/paths.md#json-paths). For example, `patient/name[1]/given` reads `given` from the first item in the `name` array.
