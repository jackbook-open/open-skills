# open-skills

鍙鐢ㄧ殑涓汉鎶€鑳介泦鍚堛€傛瘡涓?skill 鐨勮鏄庡拰閰嶅鑴氭湰鏀惧湪 `skills/<skill-name>/` 涓嬨€?

| Skill | 鐢ㄩ€?|
| --- | --- |
| [windows-c-drive-clean](skills/windows-c-drive-clean/SKILL.md) | Windows C 鐩樼┖闂村垎鏋愩€佺紦瀛樻竻鐞嗛瑙堝拰鍒嗙骇娓呯悊娴佺▼ |
| [speckit-specify](skills/speckit-specify/SKILL.md) | 鐢熸垚甯﹂獙璇佺瓥鐣ュ拰璺ㄤ細璇濇仮澶嶈姹傜殑鍔熻兘瑙勬牸 |
| [speckit-plan](skills/speckit-plan/SKILL.md) | 鐢熸垚璁捐浜х墿銆侀獙璇佺瓥鐣ュ拰鎵ц鐘舵€佹枃浠?|
| [speckit-tasks](skills/speckit-tasks/SKILL.md) | 鐢熸垚甯﹂獙璇佸懡浠ゃ€佸弽棣堥棴鐜拰鎭㈠妫€鏌ョ偣鐨勪换鍔℃竻鍗?|
| [speckit-implement](skills/speckit-implement/SKILL.md) | 鎸夊皬浠诲姟鎵ц锛屽疄鐜般€侀獙璇併€佷慨澶嶃€佹彁浜ゅ苟鎸佷箙鍖栫姸鎬?|
| [speckit-analyze](skills/speckit-analyze/SKILL.md) | 妫€鏌ヨ鏍笺€佽鍒掋€佷换鍔′箣闂寸殑瑕嗙洊銆侀獙璇佸拰鎭㈠缂哄彛 |
| [speckit-converge](skills/speckit-converge/SKILL.md) | 妫€鏌ヤ唬鐮佷笌瑙勬牸鐨勫樊璺濆苟杩藉姞鍙拷韪殑鏀舵暃浠诲姟 |

## Enhanced Speckit workflow

```text
speckit-specify
  -> speckit-plan
  -> speckit-tasks
  -> speckit-analyze
  -> speckit-implement
  -> speckit-converge
  -> speckit-implement  # execute convergence tasks
```

杩欏澧炲己鐗堝鍔犱簡锛?

- `verification.md`锛氬懡浠ゃ€侀鏈熺粨鏋溿€侀獙鏀惰瘉鎹拰浜哄伐瀹℃壒鐐?
- `execution-state.md`锛氬綋鍓嶄换鍔°€佹渶鍚庣ǔ瀹氭彁浜ゃ€侀獙璇佽瘉鎹€侀樆濉為」鍜屼笅涓€姝?
- 姣忎釜浠诲姟鐨勫疄鐜?-> 杩愯妫€鏌?-> 璇诲彇澶辫触 -> 淇 -> 閲嶈窇闂幆
- 楠岃瘉閫氳繃骞跺啓鍏ヨ瘉鎹悗鎵嶈兘鎶婁换鍔℃爣璁颁负 `[X]`
- 灏忕矑搴?Git 鎻愪氦浣滀负璺ㄤ細璇濇仮澶嶅拰鍥炴粴妫€鏌ョ偣

## Installation

鎶婂搴旂殑鏁翠釜 skill 鏂囦欢澶瑰鍒跺埌鎵€鐢ㄥ伐鍏风殑 skills 鐩綍锛屼繚鐣?`SKILL.md` 涓?`scripts/` 鐨勭浉瀵逛綅缃€?

渚嬪澶嶅埗澧炲己鐗?Speckit锛?

```powershell
git clone https://github.com/<owner>/open-skills.git
Copy-Item -Recurse .\open-skills\skills\speckit-* "$HOME\.agents\skills\"
```

鍦?Codex 涓紝涔熷彲浠ユ妸浠撳簱鏀惧埌椤圭洰鐨?`.agents/skills/` 涓嬶紝鎴栨斁鍒扮敤鎴风骇 `$HOME/.agents/skills/` 涓嬶紝鐒跺悗閲嶅惎 Codex銆?

鎶€鑳藉悕绉颁娇鐢?`speckit-*`锛屽洜姝や笉浼氳鐩栧畼鏂?`speckit-*` 鎶€鑳姐€?

## Publishing notes

- 鍏紑浠撳簱鍙寘鍚彲澶嶇敤鎶€鑳斤紝涓嶈鎻愪氦鏈満杩愯鐘舵€併€佸瘑閽ャ€佹棩蹇楁垨椤圭洰绉佹湁鏂囦欢銆?
- 杩欎簺澧炲己鎶€鑳芥潵鑷?Spec Kit 鐨勫師濮嬫妧鑳界粨鏋勶紱鍙戝竷鍓嶈淇濈暀骞舵牳瀵逛笂娓歌鍙瘉鍜岀増鏉冭鏄庛€?
- 瀹夎绗笁鏂规妧鑳藉墠搴斿厛瀹￠槄 `SKILL.md`銆佽剼鏈拰鏉冮檺瑕佹眰銆?

## Windows C Drive Clean

鍦?`skills/windows-c-drive-clean/` 鐩綍鎵撳紑 PowerShell锛?

```powershell
# 鍙鍒嗘瀽
.\scripts\measure-c-drive.ps1

# 棰勮娓呯悊鐩爣锛屼笉鍒犻櫎鏂囦欢
.\scripts\clean-safe-caches.ps1

# 瀹℃牳鐩爣骞跺叧闂浉鍏冲簲鐢ㄥ悗锛屾墽琛屽凡纭鐨勬竻鐞?
.\scripts\clean-safe-caches.ps1 -Execute
```

鑴氭湰浣跨敤杩愯鏃剁敤鎴风洰褰曪紝涓嶄緷璧栦綔鑰呯殑鐢ㄦ埛鍚嶆垨鏈満瀹夎璺緞銆傛祴閲忚剼鏈笉閲囬泦绐楀彛鏍囬銆?
杩愯鎶ュ憡浠嶅彲鑳藉寘鍚湰鏈鸿矾寰勫拰绉佷汉鏂囦欢鍚嶏紝璇疯劚鏁忓悗鍐嶅垎浜€備粨搴撲笉鍖呭惈涓汉杩愯鎶ュ憡銆佹闈㈡棫鑴氭湰鎴栫浜轰笅杞芥枃浠舵竻鍗曘€?
