# 基礎設施與 DevOps 擴充套件

## 總覽

此擴充套件將 BMad 方法擴展至包含全面的基礎設施與 DevOps 功能。它專為需要在應用程式開發的同時，定義、實作與管理雲端基礎設施的團隊而設計。

## 目的

雖然核心 BMad 流程著重於從業務需求到開發 (分析師 → 產品經理 → 架構師 → Scrum Master → 開發人員)，但許多專案需要精密的基礎設施規劃與實作。此擴充套件新增了：

- 基礎設施架構設計功能
- 平台工程實作工作流程
- DevOps 自動化與 CI/CD 管線設計
- 雲端資源管理與最佳化
- 安全性與合規性驗證

## 何時使用此套件

當您的專案需要以下項目時，請安裝此擴充套件：

- 雲端基礎設施設計與實作
- Kubernetes/容器平台設定
- 服務網格與 GitOps 工作流程
- 基礎設施即程式碼 (IaC) 開發
- 平台工程與 DevOps 實務

## 包含內容

### 代理程式

- `devops.yaml` - DevOps 與平台工程代理程式設定

### 角色

- `devops.md` - DevOps 工程師角色 (Alex)

### IDE 代理程式

- `devops.ide.md` - IDE 特定的 DevOps 代理程式設定

### 範本

- `infrastructure-architecture-tmpl.md` - 基礎設施架構設計範本
- `infrastructure-platform-from-arch-tmpl.md` - 從架構範本實作平台

### 工作

- `infra/validate-infrastructure.md` - 基礎設施驗證工作流程
- `infra/review-infrastructure.md` - 基礎設施審查流程

### 檢查清單

- `infrastructure-checklist.md` - 全面的 16 項基礎設施驗證檢查清單

## 與核心 BMad 整合

此擴充套件在以下幾點與核心 BMad 流程整合：

1. **架構階段之後**：架構師可以觸發基礎設施架構設計
2. **與開發並行**：基礎設施實作可以與應用程式開發同時進行
3. **部署之前**：基礎設施必須在應用程式部署前進行驗證

## 安裝

若要安裝此擴充套件，請執行：

```bash
npm run install:expansion infrastructure
```

或手動執行：

```bash
node tools/install-expansion-pack.js infrastructure
```

這將會：

1. 將所有檔案複製到 `.bmad-core/` 中的適當位置
2. 更新任何必要的設定
3. 讓 DevOps 代理程式在團隊中可用

## 使用範例

### 1. 基礎設施架構設計

在主要架構完成後：

```bash
# 使用架構師代理程式
*create-infrastructure

# 或直接使用 DevOps 代理程式
npm run agent devops
```

### 2. 平台實作

在基礎設施架構核准後：

```bash
# DevOps 代理程式實作平台
*implement-platform
```

### 3. 基礎設施驗證

在部署之前：

```bash
# 根據檢查清單驗證基礎設施
*validate-infra
```

## 團隊整合

DevOps 代理程式可以新增至團隊設定中：

- `team-technical.yaml` - 適用於技術實作團隊
- `team-full-org.yaml` - 適用於完整的組織團隊

## 相依性

此擴充套件與以下項目搭配使用效果最佳：

- 核心 BMad 代理程式 (特別是架構師)
- 技術偏好設定文件
- 已核准的 PRD 與系統架構

## 自訂

您可以透過以下方式自訂此擴充套件：

1. 修改您雲端供應商的基礎設施範本
2. 調整檢查清單項目以符合您的合規性需求
3. 為您的特定工作流程新增自訂工作

## 注意事項

- 基礎設施工作需要真實世界的雲端憑證與設定
- 範本使用需要實際值的預留位置 ({{variable}})
- 在生產部署前務必驗證基礎設施變更

---

_版本：1.0_
_相容於：BMad 方法 v4_