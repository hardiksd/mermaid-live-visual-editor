# Detailed User Flow Scenarios

## 1. Complete User Flow - First Time User

```mermaid
flowchart TD
    Start([New User Opens Mermaid Live Editor])
    
    Start --> LoadPage[Page Loads with Default Diagram]
    LoadPage --> NoticeButton{Notices Visual Editor Button?}
    
    NoticeButton -->|No| TraditionalEdit[Uses Traditional Code Editor]
    TraditionalEdit --> LearnsAboutVE[Sees Visual Editor in UI]
    LearnsAboutVE --> NoticeButton
    
    NoticeButton -->|Yes| Curious{Curious About Feature?}
    Curious -->|No| TraditionalEdit
    Curious -->|Yes| HoverButton[Hovers Over Visual Editor Button]
    
    HoverButton --> ReadTooltip[Reads Tooltip: 'Edit diagram visually']
    ReadTooltip --> ClickButton[Clicks Visual Editor Toggle]
    
    ClickButton --> FirstTimeModal{Show First Time Tutorial?}
    FirstTimeModal -->|Yes| ShowTutorial[Show Interactive Tutorial]
    ShowTutorial --> CompleteTutorial[User Completes Tutorial]
    FirstTimeModal -->|No| SkipTutorial[Skip Tutorial]
    
    CompleteTutorial --> EnableVE[Visual Editor Enabled]
    SkipTutorial --> EnableVE
    
    EnableVE --> SeeOverlay[Sees Semi-Transparent Overlay]
    SeeOverlay --> SeeTools[Sees Drawing Tools Panel]
    
    SeeTools --> FirstAction{First Action?}
    FirstAction -->|Confused| ClickHelp[Clicks Help Icon]
    ClickHelp --> ShowGuide[Shows Quick Guide]
    ShowGuide --> FirstAction
    
    FirstAction -->|Try Drawing| SelectShape[Selects Rectangle Tool]
    SelectShape --> DrawFirstShape[Draws First Rectangle]
    DrawFirstShape --> SeePreview[Sees Shape on Overlay]
    
    SeePreview --> Reaction{User Reaction}
    Reaction -->|Excited| DrawMore[Draws More Shapes]
    Reaction -->|Confused| CheckOriginal[Checks if Original Diagram Changed]
    
    CheckOriginal --> SeeNoChange[Sees Original Unchanged]
    SeeNoChange --> Understanding[Understands Overlay Concept]
    Understanding --> DrawMore
    
    DrawMore --> AddArrow[Adds Arrow]
    AddArrow --> AddText[Adds Text Label]
    AddText --> ReviewWork[Reviews Visual Changes]
    
    ReviewWork --> ApplyDecision{Ready to Apply?}
    ApplyDecision -->|Not Sure| HoverApply[Hovers Over Apply Button]
    HoverApply --> SeeApplyTooltip[Sees 'Convert to Mermaid Code']
    SeeApplyTooltip --> ClickApply[Clicks Apply]
    
    ApplyDecision -->|Yes| ClickApply
    
    ClickApply --> LoadingState[Sees Loading Animation]
    LoadingState --> FirstSuccess{Conversion Success?}
    
    FirstSuccess -->|Yes| SeeCodeUpdate[Sees Code Editor Update]
    SeeCodeUpdate --> SeeDiagramUpdate[Sees Diagram Re-render]
    SeeDiagramUpdate --> CompareExpectation[Compares with Expectation]
    
    CompareExpectation --> Satisfied{Satisfied?}
    Satisfied -->|Yes| Success[Successful First Use]
    Satisfied -->|No| TryAgain[Tries Visual Editor Again]
    
    FirstSuccess -->|No| ErrorMessage[Sees Error Message]
    ErrorMessage --> ErrorAction{User Action?}
    ErrorAction -->|Try Again| ClickApply
    ErrorAction -->|Give Up| DisableVE[Disables Visual Editor]
    ErrorAction -->|Get Help| OpenDocs[Opens Documentation]
    
    style Start fill:#e8f5e9
    style EnableVE fill:#fff3e0
    style Success fill:#c8e6c9
    style ErrorMessage fill:#ffebee
```

## 2. Power User Flow - Complex Editing Session

```mermaid
flowchart TD
    Start([Experienced User with Complex Diagram])
    
    Start --> EnableVE[Quickly Enables Visual Editor - Keyboard Shortcut]
    EnableVE --> DrawingMode[Enters Drawing Mode]
    
    DrawingMode --> MultiSelect[Shift+Click Multiple Shapes]
    MultiSelect --> GroupShapes[Groups Selected Shapes]
    GroupShapes --> MoveGroup[Moves Grouped Shapes]
    
    MoveGroup --> DuplicateGroup[Ctrl+D Duplicates Group]
    DuplicateGroup --> ModifyDuplicate[Modifies Duplicated Shapes]
    
    ModifyDuplicate --> AddConnectors[Adds Multiple Connectors]
    AddConnectors --> StyleConnectors[Styles Connectors - Dashed/Colors]
    
    StyleConnectors --> TextAnnotations[Adds Multiple Text Annotations]
    TextAnnotations --> AlignText[Aligns Text Elements]
    
    AlignText --> QuickPreview[Space Bar - Quick Preview Mode]
    QuickPreview --> SeeResult[Sees How It Would Look]
    QuickPreview --> BackToEdit[Esc - Back to Editing]
    
    BackToEdit --> UndoStack{Uses Undo Stack}
    UndoStack -->|Ctrl+Z| UndoLast[Undo Last Action]
    UndoStack -->|Ctrl+Shift+Z| RedoAction[Redo Action]
    
    UndoLast --> HistoryPanel[Opens History Panel]
    HistoryPanel --> JumpToState[Jumps to Specific State]
    
    JumpToState --> BatchApply[Selects Apply Options]
    BatchApply --> ApplySettings{Apply Settings}
    
    ApplySettings -->|Smart Mode| SmartConvert[AI Preserves Diagram Structure]
    ApplySettings -->|Exact Mode| ExactConvert[AI Matches Visual Exactly]
    ApplySettings -->|Merge Mode| MergeConvert[AI Merges with Existing]
    
    SmartConvert --> ReviewCode[Reviews Generated Code]
    ExactConvert --> ReviewCode
    MergeConvert --> ReviewCode
    
    ReviewCode --> CodeTweaks{Needs Tweaks?}
    CodeTweaks -->|Yes| SplitView[Opens Split View]
    SplitView --> EditBoth[Edits Code and Visual Simultaneously]
    EditBoth --> LiveSync[Sees Live Sync Between Both]
    
    CodeTweaks -->|No| AcceptCode[Accepts Generated Code]
    AcceptCode --> SaveVersion[Saves as New Version]
    
    SaveVersion --> ContinueWork{Continue Working?}
    ContinueWork -->|Yes| SwitchMode[Switches Between Modes Freely]
    ContinueWork -->|No| ExportWork[Exports Diagram + Visual Notes]
    
    style Start fill:#e3f2fd
    style EnableVE fill:#fff3e0
    style SplitView fill:#f3e5f5
    style SaveVersion fill:#c8e6c9
```

## 3. Collaborative Workflow

```mermaid
flowchart TD
    Start([Team Member A Starts])
    
    Start --> CreateBase[Creates Base Diagram in Code]
    CreateBase --> ShareLink[Shares Link with Team]
    
    ShareLink --> MemberB[Team Member B Opens Link]
    MemberB --> EnableVEb[Enables Visual Editor]
    EnableVEb --> AddNotes[Adds Visual Notes/Suggestions]
    
    AddNotes --> CommentMode[Switches to Comment Mode]
    CommentMode --> AddComments[Adds Numbered Comments]
    AddComments --> DrawSuggestions[Draws Suggested Changes]
    
    DrawSuggestions --> SaveState[Saves Visual State]
    SaveState --> GenerateShareLink[Generates Share Link with Visual]
    
    GenerateShareLink --> SendToA[Sends to Member A]
    SendToA --> MemberAReview[Member A Reviews]
    
    MemberAReview --> SeeVisualLayer[Sees Visual Suggestions Layer]
    SeeVisualLayer --> ToggleLayer[Toggles Visual Layer On/Off]
    
    ToggleLayer --> ReviewEach{Review Each Suggestion}
    ReviewEach -->|Accept| ApplySuggestion[Apply Individual Suggestion]
    ReviewEach -->|Modify| EditSuggestion[Edit Before Applying]
    ReviewEach -->|Reject| SkipSuggestion[Skip Suggestion]
    
    ApplySuggestion --> UpdateCode[Updates Mermaid Code]
    EditSuggestion --> ModifyVisual[Modifies Visual First]
    ModifyVisual --> ApplyModified[Applies Modified Version]
    
    UpdateCode --> MergeChanges[Merges All Accepted Changes]
    ApplyModified --> MergeChanges
    
    MergeChanges --> FinalReview[Final Review]
    FinalReview --> ShareFinal[Shares Final Version]
    
    ShareFinal --> TeamReview[Whole Team Reviews]
    TeamReview --> Approval{Team Approval?}
    
    Approval -->|Yes| PublishDiagram[Publish Final Diagram]
    Approval -->|No| MoreIterations[More Visual Iterations]
    MoreIterations --> MemberB
    
    style Start fill:#e8f5e9
    style CommentMode fill:#fff9c4
    style MergeChanges fill:#e1f5fe
    style PublishDiagram fill:#c8e6c9
```

## 4. Mobile/Touch Device User Flow

```mermaid
flowchart TD
    Start([User on Tablet/Touch Device])
    
    Start --> OpenEditor[Opens Mermaid Editor]
    OpenEditor --> TouchVE[Taps Visual Editor Button]
    
    TouchVE --> TouchOverlay[Touch-Optimized Overlay Appears]
    TouchOverlay --> TouchTools[Larger Touch-Friendly Tools]
    
    TouchTools --> SelectTool{Select Drawing Tool}
    SelectTool -->|Rectangle| TouchDraw[Touch & Drag to Draw]
    SelectTool -->|Circle| TouchDraw
    SelectTool -->|Line| TouchPoints[Tap Start, Tap End]
    
    TouchDraw --> PinchZoom[Pinch to Zoom Canvas]
    PinchZoom --> PanCanvas[Two-Finger Pan]
    
    TouchPoints --> DoubleTap[Double-Tap to Edit]
    DoubleTap --> TouchEdit[Edit Shape Properties]
    
    TouchEdit --> TouchSelect[Long-Press to Select]
    TouchSelect --> TouchMenu[Context Menu Appears]
    
    TouchMenu --> TouchOptions{Touch Options}
    TouchOptions -->|Copy| CopyShape[Copy Selected]
    TouchOptions -->|Delete| DeleteShape[Delete Selected]
    TouchOptions -->|Style| StyleMenu[Open Style Menu]
    
    StyleMenu --> ColorPicker[Touch-Friendly Color Picker]
    ColorPicker --> ApplyStyle[Apply Style Changes]
    
    ApplyStyle --> GestureUndo[Three-Finger Swipe to Undo]
    GestureUndo --> ContinueEdit[Continue Editing]
    
    ContinueEdit --> TouchApply[Large Apply Button]
    TouchApply --> Processing[Processing Indicator]
    
    Processing --> Success{Success?}
    Success -->|Yes| ViewResult[View Updated Diagram]
    Success -->|No| TouchError[Touch-Friendly Error Dialog]
    
    TouchError --> ErrorOptions{Error Options}
    ErrorOptions -->|Retry| TouchApply
    ErrorOptions -->|Edit Code| SwitchToCode[Switch to Code View]
    ErrorOptions -->|Cancel| ContinueEdit
    
    ViewResult --> ShareOptions[Share/Export Options]
    ShareOptions --> TouchShare{Share Method}
    TouchShare -->|Copy Link| CopyToClipboard[Copy to Clipboard]
    TouchShare -->|Share Sheet| NativeShare[Native Share Dialog]
    
    style Start fill:#e3f2fd
    style TouchOverlay fill:#fff3e0
    style TouchMenu fill:#f3e5f5
    style ViewResult fill:#c8e6c9
```

## 5. Error Recovery and Learning Flow

```mermaid
flowchart TD
    Start([User Encounters Error])
    
    Start --> ErrorType{Error Type}
    
    ErrorType -->|Network| NetworkError[Network Error Shown]
    NetworkError --> OfflineMode[Enable Offline Mode]
    OfflineMode --> LocalSave[Save Visual Edits Locally]
    LocalSave --> RetryLater[Retry When Online]
    
    ErrorType -->|LLM| LLMError[LLM Generation Error]
    LLMError --> ShowExample[Show Example of Expected Input]
    ShowExample --> SimplifyDrawing[User Simplifies Drawing]
    SimplifyDrawing --> RetrySimpler[Retry with Simpler Input]
    
    ErrorType -->|Syntax| SyntaxError[Invalid Mermaid Syntax]
    SyntaxError --> HighlightIssue[Highlight Problematic Area]
    HighlightIssue --> SuggestFix[Suggest Common Fixes]
    SuggestFix --> ApplyFix{Apply Suggested Fix?}
    
    ApplyFix -->|Yes| AutoFix[Auto-Apply Fix]
    ApplyFix -->|No| ManualFix[Open Manual Editor]
    ApplyFix -->|Learn| LearnMore[Open Learning Resources]
    
    LearnMore --> Tutorial{Tutorial Type}
    Tutorial -->|Video| VideoGuide[Watch Video Guide]
    Tutorial -->|Interactive| InteractiveTut[Interactive Tutorial]
    Tutorial -->|Docs| Documentation[Read Documentation]
    
    VideoGuide --> TryAgain[Try Visual Editor Again]
    InteractiveTut --> PracticeMode[Enter Practice Mode]
    Documentation --> Examples[Browse Examples]
    
    PracticeMode --> SafeEnvironment[Safe Practice Environment]
    SafeEnvironment --> GuidedExercises[Guided Exercises]
    GuidedExercises --> BuildConfidence[Build Confidence]
    BuildConfidence --> ReturnToWork[Return to Real Work]
    
    Examples --> CopyExample[Copy Example to Editor]
    CopyExample --> ModifyExample[Modify for Needs]
    ModifyExample --> Success[Successful Use]
    
    RetrySimpler --> RetryResult{Success?}
    RetryResult -->|Yes| Success
    RetryResult -->|No| GetHelp[Get Human Help]
    
    GetHelp --> HelpOptions{Help Options}
    HelpOptions -->|Community| ForumPost[Post to Forum]
    HelpOptions -->|Support| ContactSupport[Contact Support]
    HelpOptions -->|AI Chat| ChatAssistant[Chat with AI Assistant]
    
    style NetworkError fill:#ffebee
    style LLMError fill:#ffebee
    style SyntaxError fill:#ffebee
    style Success fill:#c8e6c9
    style PracticeMode fill:#e8f5e9
```

## 6. Advanced Features Discovery Flow

```mermaid
flowchart TD
    Start([Regular Visual Editor User])
    
    Start --> BasicUse[Using Basic Features]
    BasicUse --> Notice{Notices Advanced Features?}
    
    Notice -->|Menu| ExploreMenu[Explores Menu Options]
    Notice -->|Shortcuts| DiscoverShortcuts[Discovers Keyboard Shortcuts]
    Notice -->|Tips| SeeTips[Sees Contextual Tips]
    
    ExploreMenu --> FindLayers[Finds Layers Panel]
    FindLayers --> TryLayers[Tries Layer Management]
    TryLayers --> LayerFeatures{Layer Features}
    
    LayerFeatures -->|Lock| LockBackground[Locks Background Layer]
    LayerFeatures -->|Hide| HideLayers[Hides/Shows Layers]
    LayerFeatures -->|Reorder| ReorderLayers[Reorders Layers]
    
    DiscoverShortcuts --> QuickActions[Learns Quick Actions]
    QuickActions --> Efficiency[Improves Efficiency]
    
    SeeTips --> Templates[Discovers Templates]
    Templates --> UseTemplate[Uses Shape Templates]
    UseTemplate --> CustomTemplate[Creates Custom Template]
    
    CustomTemplate --> SaveTemplate[Saves as Reusable]
    SaveTemplate --> ShareTemplate[Shares with Team]
    
    Efficiency --> PowerFeatures{Power Features}
    PowerFeatures -->|Macros| RecordMacro[Records Action Macro]
    PowerFeatures -->|Batch| BatchOperations[Batch Operations]
    PowerFeatures -->|Scripts| CustomScripts[Custom Scripts]
    
    RecordMacro --> PlaybackMacro[Plays Back Macro]
    BatchOperations --> MultiApply[Apply to Multiple]
    CustomScripts --> Automation[Automates Workflow]
    
    Automation --> Integration{Integration Features}
    Integration -->|API| UseAPI[Uses API Mode]
    Integration -->|Plugins| InstallPlugins[Installs Plugins]
    Integration -->|Export| AdvancedExport[Advanced Export Options]
    
    UseAPI --> Programmatic[Programmatic Control]
    InstallPlugins --> ExtendedFeatures[Extended Features]
    AdvancedExport --> CustomFormats[Custom Output Formats]
    
    style Start fill:#f9f9f9
    style PowerFeatures fill:#f3e5f5
    style Automation fill:#e8eaf6
    style Integration fill:#e0f2f1
```

These detailed user flows cover:

1. **First-time user experience** - Including tutorial, learning curve, and first success
2. **Power user workflows** - Advanced features, keyboard shortcuts, and efficient editing
3. **Collaborative workflows** - Team-based visual editing and review processes
4. **Mobile/touch device flows** - Touch-optimized interactions and gestures
5. **Error recovery flows** - How users learn from and recover from various errors
6. **Feature discovery flows** - How users progressively discover advanced features

Each flow considers different user types, skill levels, and use cases to ensure the visual editor is accessible and useful for everyone.