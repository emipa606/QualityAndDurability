# GitHub Copilot Instructions for Quality And Durability (Continued) Mod

## Mod Overview and Purpose
The Quality And Durability (Continued) mod is an update to the Amnabis mod. It aims to enhance the gameplay experience by introducing quality-based adjustments to the maximum hit points of weapons and armor in RimWorld. This mod provides mod settings that allow players to customize the quality multipliers, offering more control over the balance of equipment durability.

## Key Features and Systems
### Quality Multipliers
- **Mod Settings:** Allows players to adjust quality multipliers, which affect the maximum hit points of weapons and armor.
- **Dynamic Adjustments:** The mod dynamically applies these settings to modify the hit points based on the quality of the items.

### XML Integration
The mod uses XML files for configuration and metadata:
- **About.xml:** Contains metadata about the mod, including dependencies such as `brrainz.harmony`.

### Harmony Patching
The mod uses the Harmony patching library to modify vanilla RimWorld code:
- **Harmony_QualityAndDurability.cs:** Contains the main harmony patches that adjust the maximum hit points based on the quality of items.
- **CompQuality_SetQuality.cs:** Postfix patch to set the quality of items.
- **Thing_MaxHitPoints.cs:** Postfix patch to adjust the maximum hit points of items based on their quality.

## Coding Patterns and Conventions
- **Harmony Patching:** The mod heavily relies on Harmony for patching vanilla RimWorld code. Patches are located in the `Harmony_QualityAndDurability.cs` file.
- **Mod Settings:** The mod provides a settings window accessible through the RimWorld mod settings menu. The settings are managed in the `QualityAndDurabilitySettings.cs` file.
- **XML Files:** All XML configuration is done in the `About.xml` file, which includes metadata and dependencies.
- **Code Organization:** The code is organized into several files, each responsible for a specific aspect of the mod:
  - **CompQuality_SetQuality.cs:** Handles setting the quality of items.
  - **Harmony_QualityAndDurability.cs:** Contains the main harmony patches.
  - **QualityAndDurabilityMod.cs:** Main mod class handling initialization and settings.
  - **QualityAndDurabilitySettings.cs:** Manages the mod settings.
  - **Thing_MaxHitPoints.cs:** Adjusts the maximum hit points of items based on their quality.

## XML Integration
The mod uses XML for configuration and metadata. The primary XML file is `About.xml`, which includes:
- **Metadata:** Information about the mod such as its name, author, and package ID.
- **Dependencies:** Lists the dependencies required by the mod, such as `brrainz.harmony`.

## Harmony Patching
The mod uses Harmony to patch vanilla RimWorld code:
- **Harmony_QualityAndDurability.cs:** Contains the main harmony patches that adjust the maximum hit points based on the quality of items.
- **CompQuality_SetQuality.cs:** Postfix patch to set the quality of items.
- **Thing_MaxHitPoints.cs:** Postfix patch to adjust the maximum hit points of items based on their quality.

### Example Harmony Patch
csharp
public static class Harmony_QualityAndDurability
{
    public static void AdjustSwitch()
    {
        var originalMethod = AccessTools.Method(typeof(Thing), "SetMaxHitPoints");
        var postfixMethod = AccessTools.Method(typeof(Thing_MaxHitPoints), "Postfix");
        HarmonyInstance harmony = HarmonyInstance.Create("Mlie.QualityAndDurability");
        harmony.Patch(originalMethod, null, new HarmonyMethod(postfixMethod));
    }
}


## Suggestions for Copilot
- **Code Completion:** Use Copilot to complete Harmony patch code and other repetitive tasks.
- **Documentation:** Use Copilot to generate or complete documentation for new features or changes.
- **Settings Window:** Use Copilot to assist in adding or modifying the mod settings window.
- **XML Configuration:** Use Copilot to generate or complete XML configuration files for the mod.
- **Error Handling:** Use Copilot to help with error handling and logging within the mod.

By following these guidelines, developers can effectively use GitHub Copilot to enhance their productivity and maintain high-quality code for the Quality And Durability (Continued) mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

