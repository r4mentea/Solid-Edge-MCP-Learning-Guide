# Download and Install Designcenter Solid Edge

**Goal:** Install the Windows desktop version of Solid Edge and confirm that it opens before setting up the MCP server.

Already have the Windows desktop version of Designcenter Solid Edge 2025 or later installed? You can skip this guide.

## 1. Choose how you will access Solid Edge

**Recommended for personal learning:** If you do not already have a Solid Edge licence, consider starting with the [free trial](https://solidedge.siemens.com/en/try-now/). It gives you an opportunity to explore Solid Edge and follow the Learning Hub exercises before deciding whether you need a longer-term licence. Check the trial page for current eligibility, duration and conditions.

Other access options:

- **Company or existing licence:** Use the download provided through your organisation or Siemens account. If you cannot access the installer, contact your software administrator or Siemens support.
- **Student or educator:** Check whether your school provides a Solid Edge student or education licence and download instructions.
- **Personal learning:** Visit Siemens' [Free Software page](https://solidedge.siemens.com/en/free-software/) to review the available options, including the Community Edition.

**Important:** Community Edition is intended for personal, non-commercial use and has file compatibility and drawing watermark limitations. Read the licence terms before choosing it. A trial or student licence may have different conditions.

## 2. Check your computer

Before downloading, check that your computer meets the requirements for the Solid Edge version you plan to install.

### Solid Edge system requirements

| Specification | Minimum | Recommended |
|---|---|---|
| Windows | Windows 10/11 Pro or Enterprise (64-bit, while supported by Microsoft) | Windows 10/11 Pro or Enterprise (64-bit, while supported by Microsoft) |
| RAM | 16 GB (commercial) / 8 GB (academic) | 32 GB or more |
| Free storage | 12 GB | 12 GB or more |
| Display resolution | 1920 × 1080 | 1920 × 1080 |
| Video RAM | — | 2 GB or more |

*These specifications are based on Siemens' published Solid Edge 2026 requirements. Requirements may change between releases.*

- Windows Home Edition is not supported.
- Check Siemens' [latest system requirements](https://solidedge.siemens.com/en/resources/system-requirements/) for the version you intend to install.

If you are using a company or school computer, check with IT before installing software.

## 3. Download the installer

1. Open the Siemens download page or the download link provided by your organisation or school.
2. Sign in or create a Siemens account if the page requests one.
3. Select the appropriate Solid Edge desktop release and edition for your licence.
4. Download the installer using the instructions on the Siemens page.

**You should see:** The installer download completing in your browser, or the Siemens download manager opening if that method is used.

If you cannot see a download option, your account may not have access to that edition. Check your licence or contact your organisation, school or Siemens support rather than downloading an installer from an unofficial website.

## 4. Install Solid Edge

1. Locate the downloaded installer.
2. Run it. If Windows asks for permission, continue only if the installer came from Siemens or your authorised organisation.
3. Follow the installation prompts and keep the default options unless your IT administrator has instructed otherwise.
4. Wait for the installation to finish.
5. Restart Windows if the installer requests it.

**You should see:** A completed installation message, and Solid Edge available from the Windows Start menu.

If installation is blocked or an administrator password is required, contact IT. Do not try to bypass company security controls.

## 5. Open and check Solid Edge

1. Launch Designcenter Solid Edge from the Windows Start menu.
2. Complete any licence sign-in or activation steps shown.
3. Wait for the application to finish loading.
4. Open a new blank Part document, if your licence allows it.

**You should see:** The Solid Edge application window and a new Part workspace. If a licence or activation message appears, follow the authorised sign-in instructions or contact your licence administrator.

## 6. Check the version

In Solid Edge, open **Help → About** and check the installed version.

This MCP learning guide is intended for the **Windows desktop version of Designcenter Solid Edge 2025 or later**, including 2025, 2026 and 2027. The MCP server communicates with the local desktop application through Windows COM automation.

**Important:** Designcenter X Solid Edge accessed only through a web browser is not a replacement for the Windows desktop application required by this local MCP setup.

## Ready for MCP setup?

Once the desktop application opens successfully and your licence is active, continue to [Module 02 — Setup and Connection](02_Setup_and_Connection.md).

For the MCP connection, keep Solid Edge installed on the same Windows computer where the local MCP server will run.
