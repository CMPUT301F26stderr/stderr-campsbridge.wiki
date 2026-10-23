AI tools assisted with design ideas, development setup, and document editing. The table summarizes the recorded use; the examples below preserve the prompts and outputs from project preparation.

| Area | Recorded tool/model | Use |
| --- | --- | --- |
| UI design | GPT Image 2 | Generate screen-layout references before Figma design. |
| Development setup | GPT 6.1 SOL | Help with Nix, GitHub Actions, and pre-commit configuration. |
| Documentation | GPT 6.1 SOL | Organize notes and requirement tables, check grammar, and format Markdown. |

The examples are preparation records, not current setup instructions or additional requirements. Use the repository configuration and agreed requirements for development.

## Examples

<details>
<summary>UI layout prompt and use</summary>

> Generate a clean mobile UI layout wireframe for an Android Material 3 application screen titled "My lotteries".
>
> Top app bar:
> - Screen title: "My lotteries" left-aligned in semi-bold headline text.
> - Top-right action button: Question-mark assistance/help icon with circular touch target.
>
> Segmented navigation control:
> - Paging tab bar placed directly beneath the app bar with three tabs: "Action needed", "Waiting", and "History".
> - Active tab: "History" is currently selected with a primary highlight indicator underneath; other tabs are in inactive neutral tone.
>
> Main content list (vertical card list):
> - Display exactly three structured entry cards with light card background and subtle divider lines:
>   1. Card 1: Primary title "Spring opener 2027", secondary text "May 14 – 17, 2027", status badge chip labeled "Not selected" with neutral outline styling, and a right-chevron navigation arrow.
>   2. Card 2: Primary title "April early bird 2027", secondary text "Apr 23 – 25, 2027", status badge chip labeled "Declined this opportunity" with muted warning container styling, and a right-chevron navigation arrow.
>   3. Card 3: Primary title "Winter shoulder 2026", secondary text "Nov 6 – 8, 2026", status badge chip labeled "Booking deadline passed" with disabled text styling, and a right-chevron navigation arrow.
>
> Bottom navigation bar:
> - Fixed persistent bottom bar with five destinations, each having a distinct vector icon and text label:
>   1. "Explore" (compass icon)
>   2. "My lotteries" (ticket/calendar icon, shown in selected active state)
>   3. "Reservations" (book/bookmark icon)
>   4. "Inbox" (envelope/notification bell icon with small unread dot)
>   5. "Profile" (user account avatar icon)
>
> Clean mobile screen aspect ratio 9:16, neutral slate background, high contrast legible typography, no extraneous background noise.

**Output & application:** The generated image served as a layout guide for element spacing, card padding, and badge placement. All final storyboard screens, component hierarchies, typography, Material 3 color roles, and interactive transitions were constructed manually in Figma.

</details>

<details>
<summary>Nix setup prompt and output</summary>

> Write a declarative Nix flake (`flake.nix`) providing a reproducible `devShell` for Android development on Linux x86_64. The shell must include:
> - OpenJDK 17 (`pkgs.jdk17`)
> - Android command-line tools and platform tools
> - Gradle 8.x compatible build environment
> - Environment variables configuring `JAVA_HOME`, `ANDROID_HOME`, and `ANDROID_SDK_ROOT` pointing to the Nix derivations
> - A shell hook outputting the active JDK and SDK tool versions on entry.

**Output:**
```nix
{
  description = "Campsbridge Android development environment";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixpkgs-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = import nixpkgs {
          inherit system;
          config = {
            allowUnfree = true;
            android_sdk.accept_license = true;
          };
        };
      in {
        devShells.default = pkgs.mkShell {
          buildInputs = with pkgs; [
            jdk17
            android-tools
            gradle
          ];

          shellHook = ''
            export JAVA_HOME="${pkgs.jdk17.home}"
            export ANDROID_HOME="$HOME/Android/Sdk"
            export ANDROID_SDK_ROOT="$ANDROID_HOME"
            export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH"
            echo "Loaded Android dev environment with JDK: $(java -version 2>&1 | head -n 1)"
          '';
        };
      }
    );
}
```

The output was adapted into the project's root flake and supplemented with local Android SDK paths, emulator dependencies, and build toolchains. Similar syntax queries were used to check GitHub Actions YAML steps and Git pre-commit script conventions.

</details>

<details>
<summary>Documentation prompt and output</summary>

> Format the following rough meeting notes and requirement mappings into a clean GitHub Flavored Markdown table with columns: `Requirement ID`, `Actor`, `Workflow Action`, and `Verification Scope`. Fix any typos and standardize action verbs:
>
> "US 01.01.06 entrant joins active lottery from campsite details screen needs QR verification. US 01.02.01 entrant enters waiting list with optional location coordinates. US 02.05.01 owner runs lottery draw to select winners based on configured capacity. US 03.01.01 admin removes violating campsite profile with cascade clean up on images."

**Output:**

| Requirement ID | Actor | Workflow Action | Verification Scope |
| :--- | :--- | :--- | :--- |
| `US 01.01.06` | Entrant | Join active lottery from campsite details | QR code scanning and direct navigation verification |
| `US 01.02.01` | Entrant | Join lottery waiting list | Capacity validation and optional location coordinates |
| `US 02.05.01` | Owner | Execute lottery draw | Random selection within configured winner capacity |
| `US 03.01.01` | Administrator | Remove non-compliant campsite profile | Profile deletion with cascading image storage cleanup |

</details>
