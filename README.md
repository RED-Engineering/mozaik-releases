# Mozaik for Windows

Mozaik brings job planning, drawings, nesting and part preparation together in one desktop application for 64-bit Windows.

## [Download Mozaik Setup for Windows](https://github.com/RED-Engineering/mozaik-releases/releases/download/v1.1.0/Mozaik-Setup.exe)

The installer includes the desktop runtime, editors, nesting engine and post processors. No separate development environment or Demo installation is needed. Internet access and an active Mozaik account are required for sign-in and access checks.

## Set up the workshop

Use **Settings → Machines → Setup**, **CAM → Setup** or **Bend → Settings → Quick setup**. Cutting setup saves the process, maximum sheet dimensions, first sheet, output format and compensation choice. Bending setup saves the press dimensions, rated force and optional punch and die. Select **Edit** for output folders and additional stock sizes.

**Settings → Tools** has 297 Bend profiles, 1,080 catalog codes, section previews, favorites and stock by length and quantity. Add a custom punch or die from a DXF or profile points. Product codes from the TRUMPF, AMADA, WILA and Mate catalogs are inventory references. Catalog sketches and generic symbols are for identification only. Use a matching physical profile in Bend. Confirm the manufacturer rating for the exact tool and its mounting. A reference library does not establish available stock.

In **Settings → Machines**, choose the cutting process, stock sizes, measured kerf and output for each machine. Import compatible .mzk posts or choose a DXF folder. Controller compensation is the default. The supplied plasma TAP writer requires explicit CAM compensation.

Open **Settings → Profile** for your picture, name and password. Company owners can manage access and send invitations under **Settings → Permissions**. Personal accounts can skip company setup. Eligible accounts sign in automatically after registration. The account menu shows remaining trial days. Optional activity sharing is off by default.

**Windows 1.1.0** · Create an online account or sign in after installation. No payment information is required. Registration starts an eligible trial. Downloading alone does not start it.

## Installation

Use the Windows installer on the [Releases page](https://github.com/RED-Engineering/mozaik-releases/releases). Keep your internet connection available while setup downloads and verifies the program. Windows may show an unknown publisher warning for unsigned builds.

## Accounts and teams

Use an email address and a unique password of at least 12 characters. This version supports email verification and **Forgot password?** once the account service enables email delivery. Enter the eight-digit code in Mozaik within 10 minutes. A successful reset signs you out on all devices. Update to this version before verifying an older account. Each public IP address qualifies for one 60-day trial. A shared connection counts as one address. Eligible team members can join with an invitation code from the owner. Joining a team uses its existing expiry date.

Choose Personal to start independently, Company owner to create a company, or Team member to use an invitation issued for your email. Personal accounts can create a company in Profile. Only its owner can invite or remove members. Invite a friend copies the public download page and never grants membership. Use the invitee's email address and share the invitation code privately. Do not post passwords or codes in this repository. An invitation expires after seven days.

Projects and drawings stay on the workstation. Team membership manages access and does not synchronize project files across PCs.

## Usage and privacy

Open **File → Usage and privacy** to review account activity. Owners can see their team's account activity. Members see their own. Sign-in time, last connection and team changes are recorded for account administration. Trial eligibility uses a keyed fingerprint of the public network address.

You can opt in to share active time by module, interactions with app controls, issue categories, and job and export counts. Clicks are grouped into a coarse grid. Usage reports exclude filenames, job details, drawings, typed text, messages and screenshots. Turning off usage sharing clears optional daily summaries for that account. Mail supports local EML import and manual IMAP/SMTP setup. Use the provider's server details and credentials. OAuth-only accounts are unsupported. WhatsApp Web requires a linked device and a temporary session. Each signed-in member has separate local data.

## Machine output

The optional Windows Script Host helper for rebinding a moved AMADA Metalix order failed on the test PC. Keep the original package in place and verify sheet paths before opening an order.

Review the output in the machine software. The FX writer produces a preview. Native B42 forming-force calculations require a separate technology package. Load estimates use known line ratings and supported bend length. Check force, contact, tool seating, travel and clearances for the real setup. This release has no physical machine validation. A qualified operator must review all output for the specific controller and tooling before use.

This repository contains distribution files only. No account data, private signing keys, or application source belong here.
