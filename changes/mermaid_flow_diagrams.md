# Visual Editor Flow Diagrams

## 1. System Architecture Flow

```mermaid
flowchart TB
    subgraph "Existing Mermaid Live Editor"
        ME[Mermaid Editor]
        MV[Mermaid View/SVG]
        MS[Mermaid State Store]
        MC[Mermaid Compiler]
    end
    
    subgraph "New Visual Editor Components"
        VET[Visual Editor Toggle]
        VEO[Visual Editor Overlay]
        VES[Visual Editor State]
        VEC[Visual Editor Canvas]
        ST[Shape Tools]
        SC[Screenshot Capture]
        LLM[LLM Service]
    end
    
    ME --> MS
    MS --> MC
    MC --> MV
    
    VET --> VES
    VES --> VEO
    VEO --> VEC
    VEC --> ST
    
    VET -.->|"Doesn't affect"| ME
    VET -.->|"Doesn't affect"| MV
    
    VEC -->|"User draws shapes"| VES
    VES -->|"Apply clicked"| SC
    SC -->|"Capture SVG + Canvas"| LLM
    LLM -->|"Generated code"| MS
    MS -->|"Re-render"| MC
    
    style ME fill:#e1f5fe
    style MV fill:#e1f5fe
    style MS fill:#e1f5fe
    style MC fill:#e1f5fe
    style VET fill:#fff3e0
    style VEO fill:#fff3e0
    style VES fill:#fff3e0
    style VEC fill:#fff3e0
    style ST fill:#fff3e0
    style SC fill:#fff3e0
    style LLM fill:#fff3e0
```

## 2. Detailed User Interaction Flow

```mermaid
flowchart TD
    Start([User on Edit Page])
    
    Start --> ViewDiagram[View Mermaid Diagram]
    ViewDiagram --> Decision1{Enable Visual Editor?}
    
    Decision1 -->|No| EditCode[Edit Mermaid Code]
    EditCode --> UpdateDiagram[Diagram Updates]
    UpdateDiagram --> ViewDiagram
    
    Decision1 -->|Yes| ClickToggle[Click Visual Editor Toggle]
    ClickToggle --> ShowOverlay[Show Canvas Overlay]
    ShowOverlay --> ShowTools[Show Drawing Tools]
    
    ShowTools --> SelectTool{Select Tool}
    SelectTool -->|Rectangle| DrawRect[Draw Rectangle]
    SelectTool -->|Circle| DrawCircle[Draw Circle]
    SelectTool -->|Arrow| DrawArrow[Draw Arrow]
    SelectTool -->|Text| AddText[Add Text]
    
    DrawRect --> PreviewShape[Preview Shape on Canvas]
    DrawCircle --> PreviewShape
    DrawArrow --> PreviewShape
    AddText --> PreviewShape
    
    PreviewShape --> MoreShapes{Add More Shapes?}
    MoreShapes -->|Yes| SelectTool
    MoreShapes -->|No| ReviewChanges[Review Visual Changes]
    
    ReviewChanges --> ApplyDecision{Apply Changes?}
    ApplyDecision -->|Cancel| ClearCanvas[Clear Canvas]
    ClearCanvas --> Decision2{Disable Visual Editor?}
    
    ApplyDecision -->|Apply| CaptureScreen[Capture Screenshot]
    CaptureScreen --> SendLLM[Send to LLM API]
    SendLLM --> WaitResponse[Show Loading State]
    
    WaitResponse --> LLMResponse{LLM Response}
    LLMResponse -->|Success| ReceiveCode[Receive Updated Code]
    LLMResponse -->|Error| ShowError[Show Error Message]
    
    ShowError --> RetryDecision{Retry?}
    RetryDecision -->|Yes| SendLLM
    RetryDecision -->|No| KeepVisual[Keep Visual Edits]
    KeepVisual --> SelectTool
    
    ReceiveCode --> ValidateCode[Validate Mermaid Syntax]
    ValidateCode --> ValidationResult{Valid?}
    
    ValidationResult -->|Invalid| ShowValidationError[Show Validation Error]
    ShowValidationError --> ManualFix{Fix Manually?}
    ManualFix -->|Yes| EditGenerated[Edit Generated Code]
    ManualFix -->|No| KeepVisual
    
    ValidationResult -->|Valid| UpdateCode[Update Code Editor]
    UpdateCode --> RenderNew[Render New Diagram]
    RenderNew --> ClearCanvas2[Clear Canvas]
    ClearCanvas2 --> CompareResult[Compare with Expected]
    
    CompareResult --> Satisfied{Satisfied?}
    Satisfied -->|Yes| Decision2
    Satisfied -->|No| SelectTool
    
    Decision2 -->|Yes| DisableVisual[Disable Visual Editor]
    Decision2 -->|No| SelectTool
    DisableVisual --> ViewDiagram
    
    EditGenerated --> UpdateCode
    
    style Start fill:#f9f9f9
    style ClickToggle fill:#fff3e0
    style ShowOverlay fill:#fff3e0
    style CaptureScreen fill:#e8f5e9
    style SendLLM fill:#e8f5e9
    style ShowError fill:#ffebee
```

## 3. Visual-to-Code Conversion Data Flow

```mermaid
flowchart LR
    subgraph "Client Side"
        CurrentCode[Current Mermaid Code]
        VisualShapes[Visual Shapes Data]
        Screenshot[Combined Screenshot]
        Canvas[Canvas Element]
        SVG[Mermaid SVG]
    end
    
    subgraph "Capture Process"
        SVG --> Combine[Combine Layers]
        Canvas --> Combine
        Combine --> Screenshot
    end
    
    subgraph "LLM Request Preparation"
        CurrentCode --> Context[Build Context]
        VisualShapes --> Description[Generate Change Description]
        Screenshot --> Base64[Convert to Base64]
        
        Context --> Prompt[Create LLM Prompt]
        Description --> Prompt
        Base64 --> Prompt
    end
    
    subgraph "LLM Processing"
        Prompt --> LLMEngine[LLM Engine]
        LLMEngine --> Analysis[Analyze Visual Changes]
        Analysis --> CodeGen[Generate Mermaid Code]
        CodeGen --> Response[LLM Response]
    end
    
    subgraph "Response Processing"
        Response --> Extract[Extract Code]
        Extract --> Validate[Validate Syntax]
        Validate --> Success{Valid?}
        Success -->|Yes| UpdateEditor[Update Code Editor]
        Success -->|No| ErrorHandler[Handle Error]
    end
    
    style CurrentCode fill:#e3f2fd
    style Screenshot fill:#e8f5e9
    style LLMEngine fill:#fff3e0
    style UpdateEditor fill:#c8e6c9
```

## 4. Toggle State Management Flow

```mermaid
stateDiagram-v2
    [*] --> NormalMode: Initial State
    
    NormalMode --> VisualModeEnabled: Click Visual Editor Toggle
    
    state NormalMode {
        CodeEditing: Code Editing
        DiagramView: Diagram Viewing
        ConfigEditing: Config Editing
        
        CodeEditing --> DiagramView: Auto Update
        ConfigEditing --> DiagramView: Auto Update
    }
    
    state VisualModeEnabled {
        CanvasActive: Canvas Overlay Active
        ToolsVisible: Drawing Tools Visible
        ShapeDrawing: Drawing Shapes
        
        CanvasActive --> ShapeDrawing: Select Tool
        ShapeDrawing --> ShapeDrawing: Add More Shapes
    }
    
    VisualModeEnabled --> ApplyingChanges: Click Apply
    
    state ApplyingChanges {
        Capturing: Capturing Screenshot
        Sending: Sending to LLM
        Processing: Processing Response
        Updating: Updating Code
    }
    
    ApplyingChanges --> NormalMode: Success
    ApplyingChanges --> VisualModeEnabled: Error/Cancel
    
    VisualModeEnabled --> NormalMode: Click Toggle Off
    VisualModeEnabled --> NormalMode: Cancel Changes
    
    note right of VisualModeEnabled
        - Code editor remains accessible
        - Diagram view shows live preview
        - Visual edits are temporary
    end note
    
    note left of NormalMode
        - Standard Mermaid editing
        - No visual overlay
        - Direct code manipulation
    end note
```

## 5. Error Handling and Edge Cases Flow

```mermaid
flowchart TD
    UserAction[User Action in Visual Editor]
    
    UserAction --> DrawShape[Draw Shape]
    DrawShape --> CheckBounds{Within Canvas?}
    CheckBounds -->|No| ShowBoundWarning[Show Boundary Warning]
    CheckBounds -->|Yes| AddToState[Add to Visual State]
    
    UserAction --> ApplyChanges[Apply Changes]
    ApplyChanges --> CaptureProcess{Capture Success?}
    CaptureProcess -->|Failed| CaptureError[Show Capture Error]
    CaptureError --> RetryCapture{Retry?}
    RetryCapture -->|Yes| CaptureProcess
    RetryCapture -->|No| KeepEditing[Continue Editing]
    
    CaptureProcess -->|Success| SendToLLM{LLM Request}
    SendToLLM -->|Network Error| NetworkError[Show Network Error]
    NetworkError --> RetryNetwork{Retry?}
    RetryNetwork -->|Yes| SendToLLM
    RetryNetwork -->|No| SaveLocal[Save Visual State Locally]
    
    SendToLLM -->|Timeout| TimeoutError[Request Timeout]
    TimeoutError --> RetryTimeout{Retry?}
    RetryTimeout -->|Yes| SendToLLM
    RetryTimeout -->|No| ManualMode[Switch to Manual Edit]
    
    SendToLLM -->|Success| ValidateResponse{Valid Mermaid?}
    ValidateResponse -->|Invalid Syntax| SyntaxError[Show Syntax Error]
    SyntaxError --> Options{User Choice}
    Options -->|Fix Manually| CodeEditor[Open in Code Editor]
    Options -->|Try Again| SendToLLM
    Options -->|Discard| DiscardChanges[Clear Visual Edits]
    
    ValidateResponse -->|Valid| RenderCheck{Render Success?}
    RenderCheck -->|Failed| RenderError[Show Render Error]
    RenderError --> RenderOptions{User Choice}
    RenderOptions -->|Edit Code| CodeEditor
    RenderOptions -->|Revert| RevertChanges[Revert to Previous]
    
    RenderCheck -->|Success| Complete[Update Complete]
    
    style NetworkError fill:#ffebee
    style TimeoutError fill:#ffebee
    style SyntaxError fill:#ffebee
    style RenderError fill:#ffebee
    style Complete fill:#c8e6c9
```

## 6. Component Interaction Sequence

```mermaid
sequenceDiagram
    participant User
    participant Toggle as Visual Editor Toggle
    participant Overlay as Canvas Overlay
    participant Tools as Drawing Tools
    participant State as Visual State
    participant Capture as Screenshot Service
    participant LLM as LLM Service
    participant Editor as Code Editor
    participant Renderer as Mermaid Renderer
    
    User->>Toggle: Click Enable
    Toggle->>State: Set visualEditorEnabled = true
    State->>Overlay: Show overlay
    State->>Tools: Show tools
    
    User->>Tools: Select Rectangle
    Tools->>Overlay: Enable rectangle mode
    User->>Overlay: Draw rectangle
    Overlay->>State: Add shape to state
    
    User->>Tools: Click Apply
    Tools->>Capture: Initiate capture
    Capture->>Overlay: Get canvas data
    Capture->>Renderer: Get SVG data
    Capture->>Capture: Combine layers
    
    Capture->>LLM: Send screenshot + context
    LLM-->>LLM: Process image
    LLM-->>LLM: Generate code
    LLM->>Editor: Return updated code
    
    Editor->>Renderer: Validate & render
    Renderer-->>User: Show updated diagram
    Renderer->>State: Clear visual state
    State->>Overlay: Hide overlay
```

## 7. User Journey Map

```mermaid
journey
    title Visual Editor User Journey
    
    section Discovery
      See Visual Editor button: 5: User
      Hover for tooltip: 4: User
      Click to enable: 5: User
    
    section First Time Use
      See overlay appear: 4: User
      Explore drawing tools: 3: User
      Draw first shape: 4: User
      See live preview: 5: User
    
    section Making Changes
      Add multiple shapes: 4: User
      Undo last shape: 5: User
      Move shapes around: 3: User
      Add text annotations: 4: User
    
    section Applying Changes
      Click Apply button: 5: User
      See loading state: 3: User
      Wait for LLM: 2: User
      See updated diagram: 5: User
    
    section Error Scenarios
      LLM timeout: 1: User
      Invalid code generated: 2: User
      Manual fix required: 3: User
      Successfully recover: 4: User
    
    section Switching Modes
      Disable visual editor: 5: User
      Edit code directly: 5: User
      Re-enable visual editor: 5: User
      Continue where left off: 4: User
```

These diagrams comprehensively cover:
1. How the visual editor integrates without affecting existing functionality
2. Complete user flows including all decision points
3. Data flow for the visual-to-code conversion
4. State management for toggling between modes
5. Error handling and edge cases
6. Component interactions via sequence diagram
7. User journey mapping

The key design principle is that the visual editor is completely optional and non-invasive - users can toggle it on/off at any time without losing their work in either mode.