Yowkeesさんのデフォルトfirmwareに以下の手を加えている。
macbook(togakushi): $HOME/pub/keyball (my-config branch) 

ビルド方法については↓こちらを参照

https://github.com/Yowkees/keyball/tree/main/qmk_firmware/keyboards/keyball

ProMicroへのfirmwareの書き込みは↓こちらのWeb Updaterを使用

https://sekigon-gonnoc.github.io/promicro-web-updater/index.html


- レイヤの追加 4 → 7 
- デフォルトのスクロール速度を遅く 4 → 5
- スクロールモードの無効化 （明示的にボタン kb7 を押したときだけスクロールモードになる ）

```
$ git diff
diff --git a/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/config.h b/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/config.h
index 9736eae..600c5c8 100644
--- a/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/config.h
+++ b/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/config.h
@@ -36,4 +36,10 @@ along with this program.  If not, see <http://www.gnu.org/licenses/>.
 #define TAP_CODE_DELAY 5
 
 #define POINTING_DEVICE_AUTO_MOUSE_ENABLE
-#define AUTO_MOUSE_DEFAULT_LAYER 1
+#define AUTO_MOUSE_DEFAULT_LAYER 6
+
+// レイヤー数
+#define DYNAMIC_KEYMAP_LAYER_COUNT 7
+
+// スクロール速度
+#define KEYBALL_SCROLL_DIV_DEFAULT 5
diff --git a/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/keymap.c b/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/keymap.c
index 09fe537..a6220ca 100644
--- a/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/keymap.c
+++ b/qmk_firmware/keyboards/keyball/keyball44/keymaps/via/keymap.c
@@ -50,12 +50,34 @@ const uint16_t PROGMEM keymaps[][MATRIX_ROWS][MATRIX_COLS] = {
     RGB_RMOD , RGB_HUD  , RGB_SAD  , RGB_VAD  , _______  , SCRL_DVD ,                                        CPI_D1K  , CPI_D100 , CPI_I100 , CPI_I1K  , _______  , KBC_SAVE ,
                   QK_BOOT  , KBC_RST  , _______  ,        _______  , _______  ,                   _______  , _______  , _______       , KBC_RST  , QK_BOOT
   ),
+
+  [4] = LAYOUT_universal(
+    RGB_TOG  , AML_TO   , AML_I50  , AML_D50  , _______  , _______  ,                                        RGB_M_P  , RGB_M_B  , RGB_M_R  , RGB_M_SW , RGB_M_SN , RGB_M_K  ,
+    RGB_MOD  , RGB_HUI  , RGB_SAI  , RGB_VAI  , _______  , SCRL_DVI ,                                        RGB_M_X  , RGB_M_G  , RGB_M_T  , RGB_M_TW , _______  , _______  ,
+    RGB_RMOD , RGB_HUD  , RGB_SAD  , RGB_VAD  , _______  , SCRL_DVD ,                                        CPI_D1K  , CPI_D100 , CPI_I100 , CPI_I1K  , _______  , KBC_SAVE ,
+                  QK_BOOT  , KBC_RST  , _______  ,        _______  , _______  ,                   _______  , _______  , _______       , KBC_RST  , QK_BOOT
+  ),
+
+  [5] = LAYOUT_universal(
+    RGB_TOG  , AML_TO   , AML_I50  , AML_D50  , _______  , _______  ,                                        RGB_M_P  , RGB_M_B  , RGB_M_R  , RGB_M_SW , RGB_M_SN , RGB_M_K  ,
+    RGB_MOD  , RGB_HUI  , RGB_SAI  , RGB_VAI  , _______  , SCRL_DVI ,                                        RGB_M_X  , RGB_M_G  , RGB_M_T  , RGB_M_TW , _______  , _______  ,
+    RGB_RMOD , RGB_HUD  , RGB_SAD  , RGB_VAD  , _______  , SCRL_DVD ,                                        CPI_D1K  , CPI_D100 , CPI_I100 , CPI_I1K  , _______  , KBC_SAVE ,
+                  QK_BOOT  , KBC_RST  , _______  ,        _______  , _______  ,                   _______  , _______  , _______       , KBC_RST  , QK_BOOT
+  ),
+
+  [6] = LAYOUT_universal(
+    RGB_TOG  , AML_TO   , AML_I50  , AML_D50  , _______  , _______  ,                                        RGB_M_P  , RGB_M_B  , RGB_M_R  , RGB_M_SW , RGB_M_SN , RGB_M_K  ,
+    RGB_MOD  , RGB_HUI  , RGB_SAI  , RGB_VAI  , _______  , SCRL_DVI ,                                        RGB_M_X  , RGB_M_G  , RGB_M_T  , RGB_M_TW , _______  , _______  ,
+    RGB_RMOD , RGB_HUD  , RGB_SAD  , RGB_VAD  , _______  , SCRL_DVD ,                                        CPI_D1K  , CPI_D100 , CPI_I100 , CPI_I1K  , _______  , KBC_SAVE ,
+                  QK_BOOT  , KBC_RST  , _______  ,        _______  , _______  ,                   _______  , _______  , _______       , KBC_RST  , QK_BOOT
+  ),
+
 };
 // clang-format on
 
 layer_state_t layer_state_set_user(layer_state_t state) {
     // Auto enable scroll mode when the highest layer is 3
-    keyball_set_scroll_mode(get_highest_layer(state) == 3);
+    //keyball_set_scroll_mode(get_highest_layer(state) == 3);
     return state;
```

- auto_mouse_layerタイムアウトの最小値を100msecから1000msecに、最大値を1000msecから10000msecにした
- auto_mouse_layerタイムアウトの増加量(kb_11)、減少量(kb_12)を50msecから500msecにした

```
$ git diff                                                        
diff --git a/qmk_firmware/keyboards/keyball/lib/keyball/keyball.c b/qmk_firmware/keyboards/keyball/lib/keyball/keyball.c
index 07efac7..ee2e1a7 100644
--- a/qmk_firmware/keyboards/keyball/lib/keyball/keyball.c
+++ b/qmk_firmware/keyboards/keyball/lib/keyball/keyball.c
@@ -30,7 +30,7 @@ const uint8_t CPI_MAX        = pmw3360_MAXCPI + 1;
 const uint8_t SCROLL_DIV_MAX = 7;
 
 const uint16_t AML_TIMEOUT_MIN = 100;
-const uint16_t AML_TIMEOUT_MAX = 10000; // 1000 -> 10000に増やした
+const uint16_t AML_TIMEOUT_MAX = 10000; // 1000 -> 10000に増やした
 const uint16_t AML_TIMEOUT_QU  = 50;   // Quantization Unit
 
 static const char BL = '\xB0'; // Blank indicator character
@@ -737,13 +737,13 @@ bool process_record_kb(uint16_t keycode, keyrecord_t *record) {
                 break;
             case AML_I50:
                 {
-                    uint16_t v = get_auto_mouse_timeout() + 50;
+                    uint16_t v = get_auto_mouse_timeout() + 500; // 増加量を50 -> 500にした
                     set_auto_mouse_timeout(MIN(v, AML_TIMEOUT_MAX));
                 }
                 break;
             case AML_D50:
                 {
-                    uint16_t v = get_auto_mouse_timeout() - 50;
+                    uint16_t v = get_auto_mouse_timeout() - 500; // 減少量を50 -> 500にした
                     set_auto_mouse_timeout(MAX(v, AML_TIMEOUT_MIN));
                 }
                 break;
```

-----

Special keycode(kb0-15)を押すことで各種設定を変更することが可能。
https://github.com/Yowkees/keyball/blob/main/qmk_firmware/keyboards/keyball/lib/keyball/keycodes.md

スクロール速度は kb8/9で変更できる。8で遅く、9で速くなる。

auto_mause_layerは、トラックボールが動かされると自動的にマウスレイヤ（layer 6）に移動する機能。kb10でON/OFFできる。初期値はOFFなので、firmwareを書き込んだ直後は有効化されていないことに注意。

auto_mouse_layer有効時に、マウスレイヤに移動してから動きがないまま一定時間が経つと layer 0に戻る。
layer 0に戻るまでの時間（タイムアウト時間）はkb11/12で変更できる。タイムアウト時間はkb11で50msec増え、kb12で50msec減る。最小値は100msec、最大値は10000msec（最大値はfirmwareを改変して増やした。元々は1000msecだった）。

各種設定はkb1で永続化される(EEPROMに書き込まれる）。kb0でリセットされる。
永続化された設定は、Firmwareをビルドし直しPro Micro Web UpdaterでFlashし直しても初期化されない（異なる種類のfirmwareを書き込んだらさすがに初期化されるのではないか。ビルドオプションを変えるとか。）

