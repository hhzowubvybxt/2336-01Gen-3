## 1. 架构设计

```mermaid
graph TD
    subgraph "客户端 A"
        F1["React UI 层"]
        F2["加密模块 (Web Crypto API)"]
        F3["本地存储 (IndexedDB/LocalStorage)"]
        F4["同步引擎"]
    end
    
    subgraph "服务器"
        B1["Express API 层"]
        B2["同步服务"]
        B3["冲突检测"]
        B4["加密数据存储"]
    end
    
    subgraph "客户端 B"
        G1["React UI 层"]
        G2["加密模块 (Web Crypto API)"]
        G3["本地存储"]
        G4["同步引擎"]
    end
    
    F1 --> F2
    F2 --> F3
    F2 --> F4
    F4 -->|HTTPS 加密数据| B1
    G4 -->|HTTPS 加密数据| B1
    
    B1 --> B2
    B2 --> B3
    B3 --> B4
    
    style F2 fill:#e0f2fe,stroke:#0369a1
    style G2 fill:#e0f2fe,stroke:#0369a1
    style B4 fill:#fef3c7,stroke:#d97706
```

## 2. 技术描述

- **前端**：React@18 + TypeScript + TailwindCSS@3 + Vite + Zustand
- **后端**：Express@4 + TypeScript + 内存/JSON 文件存储
- **加密方案**：Web Crypto API（浏览器原生）
  - 密钥派生：PBKDF2（100,000 次迭代，SHA-256）
  - 加密算法：AES-GCM（256 位密钥，带认证标签）
  - 随机数生成：crypto.getRandomValues
- **状态管理**：Zustand
- **路由**：React Router DOM@7
- **图标**：Lucide React
- **差异比较**：自定义 diff 算法（基于字符级比较）

## 3. 目录结构

```
src/
├── components/          # UI 组件
│   ├── NoteCard.tsx     # 便签卡片
│   ├── NoteEditor.tsx   # 便签编辑器
│   ├── ConflictModal.tsx # 冲突解决弹窗
│   ├── Sidebar.tsx      # 侧边栏
│   ├── LockScreen.tsx   # 口令解锁界面
│   └── SetupScreen.tsx  # 首次设置界面
├── hooks/
│   ├── useCrypto.ts     # 加密相关 hook
│   ├── useSync.ts       # 同步相关 hook
│   └── useNotes.ts      # 便签管理 hook
├── lib/
│   ├── crypto.ts        # 加密核心逻辑
│   ├── sync.ts          # 同步核心逻辑
│   ├── diff.ts          # 差异比较算法
│   ├── storage.ts       # 本地存储封装
│   └── api.ts           # API 调用封装
├── store/
│   └── useNoteStore.ts  # Zustand store
├── types/
│   └── index.ts         # 类型定义
└── pages/
    ├── Home.tsx         # 便签列表页
    ├── NotePage.tsx     # 便签编辑页
    └── Settings.tsx     # 设置页

api/
├── routes/
│   └── notes.ts         # 便签 API 路由
├── services/
│   └── noteService.ts   # 便签业务逻辑
├── store/
│   └── dataStore.ts     # 数据存储（内存/JSON）
└── types/
    └── index.ts         # 共享类型定义

shared/
└── types.ts             # 前后端共享类型
```

## 4. 路由定义

| 路由 | 页面 | 用途 |
|------|------|------|
| `/` | 解锁页面 | 口令验证入口 |
| `/setup` | 设置页面 | 首次使用设置口令 |
| `/notes` | 便签列表页 | 显示所有便签卡片 |
| `/notes/:id` | 便签编辑页 | 编辑指定便签 |
| `/settings` | 设置页 | 修改口令、同步配置 |

## 5. API 定义

### 5.1 类型定义

```typescript
// 共享类型 (shared/types.ts)
interface EncryptedNote {
  id: string;
  encryptedTitle: string;    // Base64 编码的加密标题
  encryptedContent: string;  // Base64 编码的加密内容
  iv: string;                // Base64 编码的初始化向量
  salt: string;              // Base64 编码的盐值（用于密钥派生验证）
  tag: string;               // Base64 编码的认证标签
  version: number;           // 版本号，用于冲突检测
  lastModified: number;      // 时间戳
  deviceId: string;          // 最后修改设备 ID
  contentHash: string;       // 明文内容的 SHA-256 哈希（用于冲突检测）
}

interface SyncRequest {
  deviceId: string;
  lastSyncTime: number;
  notes: EncryptedNote[];
}

interface SyncResponse {
  success: boolean;
  serverNotes: EncryptedNote[];
  conflicts: ConflictNote[];
  newSyncTime: number;
}

interface ConflictNote {
  localNote: EncryptedNote;
  serverNote: EncryptedNote;
}

interface NoteMetaData {
  id: string;
  version: number;
  lastModified: number;
  deviceId: string;
}
```

### 5.2 API 端点

| 方法 | 路径 | 描述 | 请求体 | 响应 |
|------|------|------|--------|------|
| GET | `/api/notes` | 获取所有便签元数据 | - | `NoteMetaData[]` |
| GET | `/api/notes/:id` | 获取单个加密便签 | - | `EncryptedNote` |
| POST | `/api/notes` | 创建新便签 | `EncryptedNote` | `{ id: string, version: number }` |
| PUT | `/api/notes/:id` | 更新便签（带版本检查） | `EncryptedNote` | `{ success: boolean, version: number, conflict?: EncryptedNote }` |
| DELETE | `/api/notes/:id` | 删除便签 | - | `{ success: boolean }` |
| POST | `/api/sync` | 批量同步 | `SyncRequest` | `SyncResponse` |

## 6. 服务器架构

```mermaid
graph LR
    A["API 路由层 (api/routes/notes.ts)"] --> B["业务逻辑层 (api/services/noteService.ts)"]
    B --> C["数据存储层 (api/store/dataStore.ts)"]
    B --> D["冲突检测模块"]
    
    style A fill:#dbeafe,stroke:#1d4ed8
    style B fill:#dcfce7,stroke:#166534
    style C fill:#fef3c7,stroke:#d97706
    style D fill:#fce7f3,stroke:#be185d
```

## 7. 加密协议设计

### 7.1 密钥派生流程
```
用户口令 → PBKDF2(SHA-256, 100000次迭代, 随机盐) → 256位 AES 密钥
```

### 7.2 加密流程
```
明文内容 → UTF-8 编码 → 生成随机 12字节 IV → AES-GCM 加密 → 
获取认证标签 → Base64 编码(密文 + IV + 标签) → 存储
```

### 7.3 解密流程
```
Base64 解码 → 分离 IV、密文、标签 → AES-GCM 解密 → 
认证标签验证 → UTF-8 解码 → 明文
→ 失败时抛出 DecryptError，不返回任何内容
```

### 7.4 密钥验证
- 首次设置口令时，使用派生出的密钥加密一个已知的验证字符串
- 后续解锁时，尝试解密验证字符串判断口令是否正确
- 验证失败不返回任何密文信息

## 8. 冲突检测与解决

### 8.1 冲突检测逻辑
- 每个便签维护递增的 `version` 字段
- 客户端更新时携带当前版本号
- 服务器检查版本号是否匹配
- 不匹配则返回冲突，携带服务器当前版本
- 同步时比较 `contentHash` 和 `lastModified` 判断内容是否变更

### 8.2 冲突展示
- 显示两个版本的 `lastModified` 时间和 `deviceId`
- 解密两个版本的内容后进行字符级 diff
- 绿色高亮新增内容，红色高亮删除内容
- 用户可选择保留本地版本、服务器版本，或手动编辑合并

## 9. 安全设计原则

1. **零知识架构**：服务器仅存储加密数据，无法解密任何内容
2. **端到端加密**：加密解密仅在客户端进行
3. **解密失败静默处理**：解密失败仅显示"解密失败，请检查口令"，不泄露任何内容
4. **内存安全**：敏感数据使用后立即清零
5. **HTTPS 传输**：所有网络通信使用 HTTPS
6. **认证加密**：使用 AES-GCM 同时提供保密性和完整性
7. **随机 IV**：每次加密使用新的随机 IV，避免明文模式泄露
