# Rotator Cuff
## dependencies

```graph
graph TD
    subgraph Core_System [核心穩定系統 (Core System)]
        CT[胸椎 Thoracic Spine - 活動基礎]
        SC[肩胛骨 Scapula - 動態平台]
    end

    subgraph RC_Module [旋轉肌袖模組 (Rotator Cuff Module)]
        S_Sp [棘上肌 Supraspinatus - 起始/穩定]
        I_Sp [棘下肌 Infraspinatus - 外轉/後側穩定]
        T_Min [小圓肌 Teres Minor - 外轉/後側穩定]
        S_Sc [肩胛下肌 Subscapularis - 內轉/前側穩定]
    end

    subgraph Humerus_Joint [肱骨關節 (Glenohumeral Joint) - 執行端]
        H[肱骨頭 Humerus Head]
    end

    %% 依賴關係 (Dependencies)
    Core_System -->|提供穩定基礎 (Provides Stable Base)| RC_Module
    RC_Module -->|將肱骨頭壓入關節盂 (Compresses Humerus Head)| Humerus_Joint
    S_Sp -.->|協助啟動外展 (Assists Abduction)| Humerus_Joint

    %% 負面依賴 (ADHD/協調性因素)
    ADHD_Pattern[注意力/協調性問題 - 底層異常] -.->|干擾肌肉徵召順序| RC_Module
    Core_System -.->|若核心無力| ADHD_Pattern
    ADHD_Pattern -.->|導致肱骨頭上移 (Superior Translation)| Humerus_Joint

    %% 風險區 (Risk Area)
    Humerus_Joint -.->|上方為肩峰 (Acromion) | Impingement_Zone[肩夾擠風險區 (Impingement Zone)]
```

```graph
graph TD
    subgraph Shoulder_System [肩關節動態平衡系統]
        SC[肩胛骨 Scapula <br/> 動態基底平台] --> RC[旋轉肌袖模組 <br/> Rotator Cuff Module]
        
        subgraph RC [旋轉肌袖四劍客]
            S_Sp[棘上肌 Supraspinatus <br/> 負責外展起始與將肱骨頭下拉]
            I_Sp[棘下肌 Infraspinatus <br/> 負責外轉與後側穩定]
            T_Min[小圓肌 Teres Minor <br/> 負責外轉與後側穩定]
            S_Sc[肩胛下肌 Subscapularis <br/> 負責內轉與前側穩定]
        end
        
        RC --> HH[肱骨頭 Humerus Head <br/> 確保精準旋轉，避免上位移]
    end

    style Shoulder_System fill:#f9f,stroke:#333,stroke-width:2px
```

```graph
graph TD
    subgraph Shoulder_Complex [肩關節複合體系統]
        %% 外部依賴與基礎設施
        CT[胸椎 Thoracic Spine - 活動基礎]
        SC[肩胛骨 Scapula - 動態平台]

        %% 旋轉肌袖微服務群 (核心邏輯)
        subgraph Rotator_Cuff_Module [旋轉肌袖模組 (RC Group)]
            S_Sp[棘上肌 Supraspinatus <br/> 職責：啟動外展, 將肱骨頭下拉]
            I_Sp[棘下肌 Infraspinatus <br/> 職責：外轉, 後側穩定]
            T_Min[小圓肌 Teres Minor <br/> 職責：外轉, 後側穩定]
            S_Sc[肩胛下肌 Subscapularis <br/> 職責：內轉, 前側穩定]
        end

        %% 執行端
        HH[肱骨頭 Humerus Head]

        %% 相依性與資料流 (Dependency & Data Flow)
        CT --> SC
        SC --> Rotator_Cuff_Module
        
        Rotator_Cuff_Module -->|提供壓力/穩定 (Compress & Stabilize)| HH
        
        %% 協調機制 (針對用戶背景的特殊標註)
        ADHD_Signal[神經肌肉控制異常 - 用戶風險因子] -.->|干擾徵召順序| Rotator_Cuff_Module
    end

    style Shoulder_Complex fill:#f9f,stroke:#333,stroke-width:2px
    style Rotator_Cuff_Module fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
```

```graph
graph TD
    subgraph Shoulder_Complex [肩關節複合體系統]
        %% 外部依賴與基礎設施
        CT[胸椎 Thoracic Spine - 活動基礎]
        SC[肩胛骨 Scapula - 動態平台]

        %% 旋轉肌袖微服務群 (核心邏輯)
        subgraph Rotator_Cuff_Module [旋轉肌袖模組 (RC Group)]
            S_Sp[棘上肌 Supraspinatus <br/> 職責：啟動外展, 將肱骨頭下拉以防夾擠]
            I_Sp[棘下肌 Infraspinatus <br/> 職責：外轉, 後側穩定]
            T_Min[小圓肌 Teres Minor <br/> 職責：外轉, 後側穩定]
            S_Sc[肩胛下肌 Subscapularis <br/> 職責：內轉, 前側穩定]
        end

        %% 執行端
        HH[肱骨頭 Humerus Head]

        %% 相依性與資料流 (Dependency & Data Flow)
        CT --> SC
        SC --> Rotator_Cuff_Module
        
        Rotator_Cuff_Module -->|提供壓力/穩定 (Compress & Stabilize)| HH
        
        %% 協調機制 (針對用戶背景的特殊標註)
        ADHD_Signal[神經肌肉控制異常 - 用戶風險因子] -.->|干擾徵召順序| Rotator_Cuff_Module
    end

    style Shoulder_Complex fill:#f9f,stroke:#333,stroke-width:2px
    style Rotator_Cuff_Module fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
```

```sequenceDiagram
sequenceDiagram
    autonumber
    participant User as 用戶端 (意識層)
    participant Brain as 神經系統 (控制層)
    participant Deltoid as 三角肌 (主動肌)
    participant RC as 旋轉肌袖 (穩定肌 - 棘上肌為主)
    participant Humerus as 肱骨頭
    participant Acromion as 肩峰 (碰撞點)

    User->>Brain: 發出指令：舉起手臂/投籃
    Brain-->>Deltoid: 發送動作訊號 (優先徵召)
    Brain-->>RC: 發送穩定訊號 (延遲/誤差風險)
    
    Deltoid->>Humerus: 施加強大向上拉力 (Force_Up)
    
    Note over RC, Humerus: [執行期例外偵測]
    alt 若旋轉肌袖無力或徵召失敗
        RC->>Humerus: 試圖施加向下拉力 (Force_Down < Force_Up)
        Humerus->>Acromion: 發生撞擊 (Impingement)
        Brain-->>User: 回饋：尖銳疼痛 (Pain Signal)
        Note right of User: 系統崩潰：肩夾擠症候群
    else 若核心與RC強健 (正常運作)
        RC->>Humerus: 施加足夠向下拉力 (Force_Down = Force_Up)
        Humerus->>Humerus: 精準旋轉 (Perfect Rotation)
        Note right of User: 動作成功完成
    end
```

### references
[旋轉肌袖健康風險與策略 |Gems回覆](https://share.gemini.google/jWxtr42p8pgg)

## anatomical diagram
### Shoulder

[./attachments/shoulder-anatomical-diagram(1).png](./attachments/shoulder-anatomical-diagram(1).png)

[./attachments/shoulder-anatomical-diagram(2).png](./attachments/shoulder-anatomical-diagram(2).png)

[./attachments/shoulder-anatomical-diagram(3).png](./attachments/shoulder-anatomical-diagram(3).png)

[./attachments/shoulder-anatomical-diagram(4).png](./attachments/shoulder-anatomical-diagram(4).png)

### Back (背部)

[./attachments/back-anatomical-diagram(1).png](./attachments/back-anatomical-diagram(1).png)

### 夾擠症候群

[./attachments/夾擠症候群宣導.jpg](./attachments/夾擠症候群宣導.jpg)

## body parts
棘上肌 (Supraspinatus)：負責啟動手臂外展（向側邊抬起）。它最重要的功能是將肱骨頭向下拉，防止其在三角肌收縮時直接向上撞擊肩峰（Acromion）。

棘下肌 (Infraspinatus) 與 小圓肌 (Teres Minor)：負責肩關節外轉（向外旋轉），並在手臂上舉時穩定肱骨頭後側。

肩胛下肌 (Subscapularis)：負責肩關節內轉，並穩定肱骨頭前側。

### Supraspinatus
當手臂向外抬起（外展）時，將肱骨頭向內、向下壓，防止三角肌單獨施力將肱骨頭往上扯去撞擊肩峰

### Infraspinatus
控制手臂向外旋轉，並在後側提供張力平衡。

### Teres Minor
協同棘下肌進行外轉，穩定關節後方結構。

### Subscapularis
位於肩胛骨前方，負責內轉並防止肱骨頭向前滑脫。