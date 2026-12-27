# 巢狀 Submodule：用 props 避免與父層打架（.NET）

適用情境：你的專案用 submodule 引入 `LibA`，而 `LibA` 自己也有 submodule `Common`，父層同時也直接使用 `Common`。

## 1. 為什麼會打架

```text
App/
├── libs/Common/               ← 父層的 Common
└── libs/LibA/
    ├── src/LibA/LibA.csproj
    └── libs/Common/           ← LibA 自己的 Common（重複）
```

同一個 `Common.csproj` 出現在兩個路徑，MSBuild 會當成**兩個不同的專案**，常見結果：

* NuGet 還原時出現 `Ambiguous project name 'Common'`
* 兩份 `Common.dll` 互相覆蓋，或版本不同造成執行時找不到方法

**解法：** `LibA` 不寫死 `Common` 的路徑，改用變數。單獨開發時用自己的 submodule，被別人引用時改用父層那一份。

> Git 的 submodule 本身沒有「共用父層 submodule」的設定，所以要在建置工具這層（props）處理。

## 2. 設定方式

`App` 和 `LibA` 的根目錄都放下面兩個檔案。

### `Submodules.props`（定義路徑）

```xml
<Project>
  <!-- Load the parent repo's Submodules.props first, so the outermost repo wins -->
  <PropertyGroup>
    <_ParentSubmodulesProps>$([MSBuild]::GetPathOfFileAbove('Submodules.props', '$(MSBuildThisFileDirectory)../'))</_ParentSubmodulesProps>
  </PropertyGroup>
  <Import Project="$(_ParentSubmodulesProps)" Condition="'$(_ParentSubmodulesProps)' != ''" />

  <!-- Use our own submodule only when no parent has set the path -->
  <PropertyGroup>
    <CommonRoot Condition="'$(CommonRoot)' == ''">$(MSBuildThisFileDirectory)libs/Common/</CommonRoot>
  </PropertyGroup>
</Project>
```

### `Directory.Build.props`（MSBuild 會自動載入）

```xml
<Project>
  <Import Project="$(MSBuildThisFileDirectory)Submodules.props" />
</Project>
```

如果已經有 `Directory.Build.props`，只要加上那行 `<Import>`。

### `LibA.csproj`（改用變數）

```xml
<ItemGroup>
  <!-- Before: ../../libs/Common/src/Common/Common.csproj -->
  <ProjectReference Include="$(CommonRoot)src/Common/Common.csproj" />
</ItemGroup>
```

`App` 的 csproj 也用同樣寫法。

### 結果

| 情境 | `CommonRoot` 指向 |
| --- | --- |
| 單獨開發 `LibA` | `LibA/libs/Common/` |
| `LibA` 被 `App` 引用 | `App/libs/Common/` |

## 3. 為什麼要另外建立 `Submodules.props`

MSBuild 只會自動載入**往上找到的第一個** `Directory.Build.props`。`LibA` 有自己的檔案時，父層的就不會被載入，所以要手動往上找。

用獨立檔名只會帶入路徑設定，不會讓父層的其他設定（例如 `TreatWarningsAsErrors`）影響 `LibA`。

## 4. Submodule 只抓第一層

在 `App` 裡不需要 `LibA` 內的 `Common`，所以不要加 `--recursive`：

```bash
# Clone the parent repo, then initialize first-level submodules only
git clone <App 的網址>
cd App
git submodule update --init

# Already fetched the nested one? Remove its working files
git -C libs/LibA submodule deinit -f libs/Common
```

> `deinit -f` 會丟掉該資料夾內未 commit 的修改，執行前先確認。

單獨開發 `LibA` 時，在 `LibA` 裡同樣執行 `git submodule update --init`。

CI 也只抓第一層：GitHub Actions 的 checkout 用 `submodules: true`（不是 `recursive`），GitLab 用 `GIT_SUBMODULE_STRATEGY: normal`。

## 5. 確認版本相容

共用後，`LibA` 會用**父層的 `Common` 版本**編譯，不是它自己鎖定的版本。更新前先比較：

```bash
# Version pinned by LibA
git -C libs/LibA rev-parse HEAD:libs/Common

# Version used by App
git -C libs/Common rev-parse HEAD
```

兩個 hash 不同不一定有問題，但要確認 `LibA` 能用父層的版本編譯並通過測試。

## 6. 檢查是否生效

```bash
# Should print App/libs/Common/, not App/libs/LibA/libs/Common/
dotnet msbuild libs/LibA/src/LibA/LibA.csproj -getProperty:CommonRoot
```

`-getProperty` 需要 .NET SDK 8 以上。

## 7. 常見問題

| 問題 | 處理方式 |
| --- | --- |
| 仍然出現兩個 `Common` | 檢查 `.sln` 和所有 csproj，是否還有寫死的 `libs/LibA/libs/Common` 路徑 |
| 找不到 `Common.csproj` | 先執行 `git submodule update --init`，再用第 6 節確認路徑 |
| 每一層的變數名稱 | 必須完全相同（這裡都是 `CommonRoot`），否則父層無法覆蓋 |
| `LibA` 是第三方專案，不能改 | fork 後加入 props，或改用它的 NuGet 套件 |
| `Common` 常常版本不相容 | 改發布成 NuGet 套件，由 NuGet 處理版本會比 submodule 簡單 |
