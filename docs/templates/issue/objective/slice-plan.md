<!--
Describe the slices and their dependencies for the sibling `./objective.md`.
Keep the whole document **progress-friendly**. Omit context and detail that do
not help the reader understand, act on, decide, or challenge the work.
The diagram below is illustrative: replace its fictional slices, links, waves,
and dependencies with those of the objective. Retain relevant state styling.
Never repeat progress state in Mermaid labels when class definitions show it.
Drop subsections without material content; add them as they become relevant.
-->
# Slice plan
```mermaid
flowchart TB
    %% Slice overview
    design-draft("Design Draft"):::done
    click design-draft "./slice/_slice-slug/slice.md" "Open slice"
    api-contracts("Api contract"):::done
    click api-contracts "./slice/_slice-slug/slice.md" "Open slice"
    frontend("Frontend"):::done
    click frontend "./slice/_slice-slug/slice.md" "Open slice"
    endpoint("Endpoint"):::running
    click endpoint "./slice/_slice-slug/slice.md" "Open slice"
    styling("Styling"):::refined
    click styling "./slice/_slice-slug/slice.md" "Open slice"
    some-slice6("Slice 6"):::unshaped
    click some-slice6 "./slice/_slice-slug/slice.md" "Open slice"
    permissions("Permissions"):::unshaped
    click permissions "./slice/_slice-slug/slice.md" "Open slice"
    deletion("Deletion"):::refined
    click deletion "./slice/_slice-slug/slice.md" "Open slice"
    
    %% Slice dependencies
    design-draft --> frontend & styling
    api-contracts --> endpoint
    frontend --> styling
    endpoint --> permissions
    styling --> some-slice6

    %% Wave overview
    wave1
    class wave1 accepted_wave
    wave2
    class wave2 attention_wave
    wave3
    class wave3 working_wave
    wave4
    class wave4 working_wave
    wave5
    class wave5 planned_wave

    %% Wave content
    subgraph wave1["wave1"]
        direction LR
        design-draft
        api-contracts
    end
    
    subgraph wave4["wave4"]
        subgraph wave2["wave2"]
            direction LR
            frontend
        end

        subgraph wave3["wave3"]
            direction LR
            styling
            endpoint
            permissions
        end
    end

    subgraph wave5["wave5"]
        direction LR
        some-slice6
    end
    
    %% final wave all above plus %%
    deletion

    class frontend,styling attention
    class permissions escalated
    class api-contracts,frontend,endpoint key_slice

    %% slice progress and overlays %%
    classDef unshaped fill:#1A1A1A,stroke:#777D89,stroke-width:2px
    classDef refined fill:#1E2D3C,stroke:#6495C4,stroke-width:2px
    classDef running fill:#352719,stroke:#FF850A,stroke-width:2px
    classDef done fill:#1B3029,stroke:#2D936C,stroke-width:2px
    classDef attention stroke:#9B59D0,stroke-width:6px
    classDef escalated stroke:#B83A48,stroke-width:6px
    classDef key_slice stroke-width:6px,stroke-dasharray:7 4

    %% Wave states
    classDef planned_wave fill:#111111,stroke:#92969E,stroke-width:2px
    classDef working_wave fill:#261D16,stroke:#C99052,stroke-width:2px
    classDef accepted_wave fill:#17251F,stroke:#68A88D,stroke-width:2px
    classDef attention_wave fill:#251D2D,stroke:#B6A0D0,stroke-width:4px
```

<!--
Maintain one list of slices, nested by wave where useful.
Slices have two status dots.
First dot: ⚫ no attention, 🟣 developer approval or review, 🔴 escalation.
Second: ⚪ unshaped/upcoming, 🔵 refined or approved, 🟠 running/working or under assessment, 🟢 done/accepted.
Use the linked task's status for the exact state; the dots and diagram summarize it.
Mark refined work awaiting approval and done results awaiting acceptance with 🟣 and the diagram's attention overlay.
Waves have one status dot. Slice approval, slice acceptance, wave assessment, and objective acceptance are separate.

Examples (replace with the actual list, without a visible legend):
- ⚪ [{planned wave}](#{its heading link})
  - 🟣🔵 [{refined slice needs approval}]({its task.md})
  - 🟣🟢 [**{Key slice awaiting result acceptance}**]({its task.md})
  - ⚫🟢 [{slice with a result artifact}]({its task.md}) — [result]({its single result artifact})
  - ⚫⚪ [{withdrawn slice}]({its task.md}) — {short, extraordinary status info. e.g. withdrawn}
- 🟣 [{wave awaiting assessment}](#{its heading link})
  - 🔴🟠 [{running slice escalated}]({its task.md})
-->

## Wave {wave name}
### Review
<!-- List additional verification steps and areas to focus on during review. -->
### Open topics
<!-- List unresolved topics for this wave until they are addressed. -->

## Horizon
<!-- Describe relevant work beyond the current waves, if any. -->
