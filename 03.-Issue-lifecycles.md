# Lifecycle of an Epic
```mermaid
flowchart TD
  CI((Create Issue)) --> |Set type to _Epic_| SNP[/"Status: New/Needs Prioritising"\]
  subgraph EB [EPICS BOARD]
    subgraph BR [Backlog Refinement Meeting]
      SNP -->|Maybe worked on in future| IB[/Status: Icebox\] 
      SNP -->|Set priority level| P[Priority Set]
      SNP -->|Not an Epic| T[Set to Task type]
    end
    IB -->|If reassessed| SNP
    subgraph SCRM [Scrum Meeting]
      P --->|Maybe worked on in future| IB
      P -->|Will be worked on| NU[/Status: Next Up\]
      NU -->|Needs planning| PLN[/Status: Planning\]
      PLN -->|Development starts| D[/Status: In Development\]
    end
  end
```