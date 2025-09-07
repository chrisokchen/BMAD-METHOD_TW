# 遊戲開發指南 (Phaser, JavaScript/TypeScript)

## 總覽

本文件為使用 Phaser 引擎搭配 JavaScript 或 TypeScript 進行遊戲開發建立了編碼標準、架構模式和開發實務。這些指南確保所有遊戲開發故事的一致性、效能、可維護性，並強制執行測試驅動開發 (TDD)。

## 效能哲學

遵循高效能 JavaScript 的原則：

- **「測量，不要猜測」** - 使用瀏覽器開發者工具分析所有內容
- **「專注於重要的事情：影格率和回應性」** - 效能是功能
- **「避免垃圾回收」** - 最小化配置以防止卡頓
- **「資料導向設計」** - 使用純物件和陣列實現快取友善的程式碼

## JavaScript/TypeScript 標準

### 命名慣例

**類別與檔案：**

- 類別名稱使用 PascalCase：`PlayerController`、`GameData`、`InventorySystem`
- 檔案名稱使用 kebab-case：`player-controller.js`、`game-data.ts`
- 使用描述性名稱表示用途：`GameStateManager` 而非 `GSM`

**函式與方法：**

- 函式使用 camelCase：`calculateDamage()`、`processInput()`
- 使用描述性動詞片語：`activateShield()` 而非 `shield()`
- 私有方法以底線為前置詞：`_updateHealth()`

**變數與屬性：**

- 變數使用 camelCase：`playerHealth`、`movementSpeed`
- 常數使用 UPPER_SNAKE_CASE：`MAX_HEALTH`、`GRAVITY_FORCE`
- 布林變數使用 is/has/can 前置詞：`isAlive`、`hasKey`、`canJump`
- 事件名稱使用 kebab-case：`health-changed`、`level-completed`

### TypeScript (建議用於大型專案)

**一律使用 TypeScript 以提升可維護性和可讀性：**

```typescript
// 良好 - 靜態型別
import Phaser from 'phaser';

export default class Player extends Phaser.Physics.Arcade.Sprite {
    private maxHealth: number = 100;
    private movementSpeed: number = 300.0;
    private currentHealth: number;

    constructor(scene: Phaser.Scene, x: number, y: number) {
        super(scene, x, y, 'player');
        this.currentHealth = this.maxHealth;
    }

    public takeDamage(amount: number): void {
        this.currentHealth -= amount;
        if (this.currentHealth <= 0) {
            this._die();
        }
    }

    private _die(): void {
        this.destroy();
    }
}
```

## Phaser 架構模式

### 場景式架構

**單一職責原則：**

```javascript
// GameScene.ts - 處理遊戲玩法
import Phaser from 'phaser';

export default class GameScene extends Phaser.Scene {
    constructor() {
        super('GameScene');
    }

    create() {
        // 建立玩家、敵人等
    }

    update(time: number, delta: number) {
        // 遊戲循環
    }
}

// UIScene.ts - 處理 UI
export default class UIScene extends Phaser.Scene {
    constructor() {
        super({ key: 'UIScene', active: true });
    }

    create() {
        // 建立分數、生命值等 UI 元素
    }
}
```

### 事件驅動通訊

**使用 Phaser 的事件發射器解耦系統：**

```javascript
// GameScene.ts - 發射事件
this.events.emit('player-died');

// UIScene.ts - 監聽事件
const gameScene = this.scene.get('GameScene');

gameScene.events.on('player-died', () => {
    // 顯示遊戲結束畫面
});
```

### 資料導向設計

**使用 JSON 或純物件管理遊戲資料：**

```javascript
// data/weapons.json
{
    "sword": {
        "damage": 10,
        "attackSpeed": 1.0,
        "sprite": "sword_icon"
    }
}

// Weapon.ts - 使用資料
import Phaser from 'phaser';

export default class Weapon extends Phaser.GameObjects.Sprite {
    private weaponData: any;

    constructor(scene: Phaser.Scene, x: number, y: number, key: string) {
        super(scene, x, y, key);
        this.weaponData = this.scene.cache.json.get('weapons')[key];
    }

    public getDamage(): number {
        return this.weaponData.damage;
    }
}
```

## 效能最佳化

### 物件池 (強制性，用於生成的物件)

```javascript
// BulletPool.ts - 物件池
import Phaser from 'phaser';

export default class BulletPool extends Phaser.Physics.Arcade.Group {
    constructor(scene: Phaser.Scene) {
        super(scene.physics.world, scene);

        this.createMultiple({
            classType: Bullet,
            frameQuantity: 30,
            active: false,
            visible: false,
            key: 'bullet'
        });
    }

    public fireBullet(x: number, y: number): void {
        const bullet = this.getFirstDead(true);
        if (bullet) {
            bullet.fire(x, y);
        }
    }
}
```

### 更新循環最佳化

**使用適當的更新方法：**

```javascript
// GameScene.ts
export default class GameScene extends Phaser.Scene {
    // 用於遊戲邏輯和物理
    update(time: number, delta: number) {
        // 移動、碰撞偵測
    }

    // 使用計時器或事件，而非每幀檢查
    create() {
        this.time.addEvent({
            delay: 1000,
            callback: this._checkCondition,
            callbackScope: this,
            loop: true
        });
    }

    private _checkCondition(): void {
        // 每秒檢查一次，而非 60 次
    }
}
```

### 記憶體管理

**防止記憶體洩漏：**

- 在 `destroy` 方法中移除事件監聽器
- 使用 `destroy()` 方法移除遊戲物件
- 避免在 `update()` 中建立物件

## 測試驅動開發 (強制性)

### Jest/Mocha

**先寫測試：**

```javascript
// tests/Player.test.js
import Player from '../src/Player';

describe('Player', () => {
    it('should reduce health when taking damage', () => {
        const player = new Player(new Phaser.Scene('test'), 0, 0);
        player.takeDamage(30);
        expect(player.currentHealth).toBe(70);
    });

    it('should not have negative health', () => {
        const player = new Player(new Phaser.Scene('test'), 0, 0);
        player.takeDamage(120);
        expect(player.currentHealth).toBe(0);
    });
});
```

## 輸入處理

### Phaser 輸入系統

**輸入動作組態：**

```javascript
// GameScene.ts
export default class GameScene extends Phaser.Scene {
    private cursors: Phaser.Types.Input.Keyboard.CursorKeys;

    create() {
        this.cursors = this.input.keyboard.createCursorKeys();
    }

    update() {
        if (this.cursors.left.isDown) {
            // 向左移動
        } else if (this.cursors.right.isDown) {
            // 向右移動
        }
    }
}
```

## 場景管理

### 場景載入與轉換

```javascript
// MainMenuScene.ts
export default class MainMenuScene extends Phaser.Scene {
    create() {
        this.input.on('pointerdown', () => {
            this.scene.start('GameScene');
        });
    }
}
```

## 專案結構

```
project/
├── src/
│   ├── scenes/
│   ├── prefabs/
│   └── main.ts
├── assets/
│   ├── images/
│   ├── audio/
│   └── data/
├── tests/
└── index.html
```

## 開發工作流程

### TDD 故事實作流程

1. **閱讀故事需求：**
   - 了解驗收標準
   - 識別效能需求
   - 決定 JavaScript vs TypeScript 需求

2. **先寫測試 (紅色階段)：**
   - 在 Jest/Mocha 中寫失敗的單元測試
   - 定義預期行為
   - 執行測試以確認它們失敗

3. **實作功能 (綠色階段)：**
   - 寫最少的程式碼以通過測試
   - 遵循 Phaser 模式與慣例
   - 使用 TypeScript 以提升可維護性

4. **重構 (重構階段)：**
   - 最佳化效能
   - 清理程式碼結構
   - 確保維持目標影格率
   - 執行分析器以驗證

5. **整合測試：**
   - 測試場景互動
   - 驗證效能目標
   - 在所有平台上測試

6. **更新文件：**
   - 將故事核取方塊標示為完成
   - 記錄效能指標
   - 更新檔案清單

### 效能檢查清單

- [ ] 已達成穩定的目標影格率
- [ ] 已為生成的實體實作物件池
- [ ] 未偵測到記憶體洩漏
- [ ] 已最佳化繪製呼叫
- [ ] 已使用適當的更新方法
- [ ] 事件已正確連接/中斷
- [ ] 已先寫測試 (TDD)
- [ ] 80%+ 測試涵蓋率

這些指南確保一致、高品質的 Phaser 遊戲開發，滿足效能目標、維持程式碼品質，並在所有實作故事中遵循 TDD 實務。