Hello. In this guide, I will show you the changes in script_menu.h and script_menu.c to add sprites to the callback of dynmultichoice/dynmultistack. (Written for emerald expansion 1.15.1)

<img width="240" height="160" alt="pokemon path dynmultichoice CBshowmon showcase" src="https://github.com/user-attachments/assets/2fabfd3f-58ea-414f-a93e-80896080d69a" />

Code in poryscript, using the DYN_MULTICHOICE_CB_SHOW_MON as the callback in dynmultistack
```
		dynmultipush("Bulbasaur", SPECIES_BULBASAUR)
		dynmultipush("Charmander", SPECIES_CHARMANDER)
		dynmultipush("Squirtle", SPECIES_SQUIRTLE)
		dynmultipush("Chikorita", SPECIES_CHIKORITA)
		dynmultipush("Cyndaquil", SPECIES_CYNDAQUIL)
		dynmultipush("Totodile", SPECIES_TOTODILE)
		dynmultipush("Treecko", SPECIES_TREECKO)
		dynmultipush("Torchic", SPECIES_TORCHIC)
		dynmultipush("Mudkip", SPECIES_MUDKIP)
		dynmultipush("Turtwig", SPECIES_TURTWIG)
		dynmultipush("Chimchar", SPECIES_CHIMCHAR)
		dynmultipush("Piplup", SPECIES_PIPLUP)
		dynmultipush("Snivy", SPECIES_SNIVY)
		dynmultipush("Tepig", SPECIES_TEPIG)
		dynmultipush("Oshawott", SPECIES_OSHAWOTT)
		dynmultipush("Chespin", SPECIES_CHESPIN)
		dynmultipush("Fennekin", SPECIES_FENNEKIN)
		dynmultipush("Froakie", SPECIES_FROAKIE)
		dynmultipush("Rowlet", SPECIES_ROWLET)
		dynmultipush("Litten", SPECIES_LITTEN)
		dynmultipush("Popplio", SPECIES_POPPLIO)
		dynmultipush("Grookey", SPECIES_GROOKEY)
		dynmultipush("Scorbunny", SPECIES_SCORBUNNY)
		dynmultipush("Sobble", SPECIES_SOBBLE)
		dynmultipush("Sprigatito", SPECIES_SPRIGATITO)
		dynmultipush("Fuecoco", SPECIES_FUECOCO)
		dynmultipush("Quaxly", SPECIES_QUAXLY)
		dynmultistack(0, 0, TRUE, 6, FALSE, 0, DYN_MULTICHOICE_CB_SHOW_MON)
```


# How to do it:

## In script_menu.h, add this line.

```diff
#define DYN_MULTICHOICE_CB_SHOW_ITEM  1
+ #define DYN_MULTICHOICE_CB_SHOW_MON   2
#define DYN_MULTICHOICE_CB_NONE       255
```

## In script_menu.c, add these lines.

```diff
#include "constants/seagallop.h"
#include "constants/songs.h"
+ #include "pokemon_icon.h"

#include "data/script_menu.h"
```

```diff
static void MultichoiceDynamicEventShowItem_OnSelectionChanged(struct DynamicListMenuEventArgs *eventArgs);
static void MultichoiceDynamicEventShowItem_OnDestroy(struct DynamicListMenuEventArgs *eventArgs);
+ static void MultichoiceDynamicEventShowMon_OnInit(struct DynamicListMenuEventArgs *eventArgs);
+ static void MultichoiceDynamicEventShowMon_OnSelectionChanged(struct DynamicListMenuEventArgs *eventArgs);
+ static void MultichoiceDynamicEventShowMon_OnDestroy(struct DynamicListMenuEventArgs *eventArgs);
```

In ```static const struct DynamicListMenuEventCollection sDynamicListMenuEventCollections[]```
```diff
        .OnInit = MultichoiceDynamicEventShowItem_OnInit,
        .OnSelectionChanged = MultichoiceDynamicEventShowItem_OnSelectionChanged,
        .OnDestroy = MultichoiceDynamicEventShowItem_OnDestroy
    },
+   [DYN_MULTICHOICE_CB_SHOW_MON] =
+   {
+       .OnInit = MultichoiceDynamicEventShowMon_OnInit,
+       .OnSelectionChanged = MultichoiceDynamicEventShowMon_OnSelectionChanged,
+       .OnDestroy = MultichoiceDynamicEventShowMon_OnDestroy
+   }
};
```

```diff
#define sAuxWindowId sDynamicMenuEventScratchPad[0]
#define sItemSpriteId sDynamicMenuEventScratchPad[1]
+#define sMonSpriteId sDynamicMenuEventScratchPad[2]
#define TAG_CB_ITEM_ICON 3000
```

Below the functions that handle the item sprites like```static void MultichoiceDynamicEventShowItem_OnInit```, ```static void MultichoiceDynamicEventShowItem_OnSelectionChanged``` and ```static void MultichoiceDynamicEventShowItem_OnDestroy```

Add these:
```diff
+static void MultichoiceDynamicEventShowMon_OnInit(struct DynamicListMenuEventArgs *eventArgs)
+{
+    struct WindowTemplate *template = &gWindows[eventArgs->windowId].window;
+    u32 baseBlock = template->baseBlock + template->width * template->height;
+    struct WindowTemplate auxTemplate = CreateWindowTemplate(0, template->tilemapLeft + template->width + 2, template->tilemapTop, 7, 7, 15, baseBlock);
+    u32 auxWindowId = AddWindow(&auxTemplate);
+    SetStandardWindowBorderStyle(auxWindowId, FALSE);
+    FillWindowPixelBuffer(auxWindowId, 0x11);
+    CopyWindowToVram(auxWindowId, COPYWIN_FULL);
+    sAuxWindowId = auxWindowId;
+    sMonSpriteId = MAX_SPRITES;
+}
```

```diff
+static void MultichoiceDynamicEventShowMon_OnSelectionChanged(struct DynamicListMenuEventArgs *eventArgs)
+{
+    struct WindowTemplate *template = &gWindows[eventArgs->windowId].window;
+    u32 x = template->tilemapLeft * 8 + template->width * 8 + 43;
+    u32 y = template->tilemapTop * 8 + 28;
+
+    if (sMonSpriteId != MAX_SPRITES)
+    {
+        FreeResourcesAndDestroySprite(
+            &gSprites[sMonSpriteId],
+            sMonSpriteId);
+    }
+
+    sMonSpriteId = CreateMonSprite_PicBox(eventArgs->selectedItem, x, y, 0);
+
+    gSprites[sMonSpriteId].callback = SpriteCallbackDummy;
+    gSprites[sMonSpriteId].oam.priority = 0;
+}
```

```diff
+static void MultichoiceDynamicEventShowMon_OnDestroy(struct DynamicListMenuEventArgs *eventArgs)
+{
+    ClearStdWindowAndFrame(sAuxWindowId, TRUE);
+    RemoveWindow(sAuxWindowId);
+
+    if (sMonSpriteId != MAX_SPRITES)
+    {
+        FreeResourcesAndDestroySprite(
+            &gSprites[sMonSpriteId],
+            sMonSpriteId);
+    }
+}
```
and lastly, add this
```diff
#undef sItemSpriteId
+ #undef sMonSpriteId
#undef TAG_CB_ITEM_ICON
```


