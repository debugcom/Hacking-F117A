# Hacking-F117A - Part 5

We ended Part 4 with secret airstrip missions being offered in Libya, the Persian Gulf, and the North Cape, in both F-19 and F-117A. What's happened in the 2 years since? We now have AI assisted reverse engineering projects for both games ([f19re](https://github.com/xor2003/f19re) and [F117-2](https://github.com/kylofon/F117-2)), and I recently found an interesting repo [OpenNighthawk](https://github.com/TideGear/OpenNighthawk) which fixes 2 specific issues I want to address today: secret airstrip missions in the Middle East, and credit for successful supply drops!


### Secret airstrip missions in the Middle East

In the OpenNighthawk project, TideGear was able to incorporate the info from this repo to provide a fix for the Middle East theater - something I didn't even realize needed fixing because it's totally undocumented. Let's document it here for completeness. Upon quick inspection of the me.wld data file, the triple 9s pattern tells us that there are 3 secret airstrips in the Middle East instead of the usual 2.

  ![Screenshot](Images/me_wld.png)

This also gives us the hex values for the 3 airstrips.
```
  Libya         19 and 1A
  Persian Gulf  18 and 19
  North Cape    1E and 1F
  Middle East   13, 14, and 15
```
After futzing around with these hex values in the debugger, I generated missions for each airstrip to come up with this list.
```
  Airstrip 13, located at ONC ER66
  Airstrip 14, located at ONC ER86
  Airstrip 15, located at ONC ER67
```
Recall our file offsets table from Part 3 - let's expand it to include the Middle East.
```
  address                 pg off   pg val   lb o     lb v     nc o     nc v     me o     me v
  fread(d88c, 2, 1)       0                 0                 0                 0
  fread(d33c, 2, 1)       2        40       2        25       2        2e       2        2b
  fread(cace, 2, 1)       4                 4                 4                 4
  fread(e084, 2, 1)       6                 6                 6                 6
  fread(cbde, 10, d33c)   8                 8                 8                 8
  fread(d890, 2, 1)       408      c        258      b        2e8      d        2b8      b
  fread(d3be, 24, d890)   40a               25a               2ea               2ba
  fread(d7f6, 80, 1)      5ba               3e6               4be               446
  fread(d33e, 80, 1)      63a               466               53e               4c6
  fread(d2a6, 80, 1)      6ba               4e6               5be               546
  fread(cad8, 1, 100)     73a               566               63e               5c6
  fread(dd70, 1, 2ee)     83a               666               73e               6c6

                          70A      50       53A      54       607      49       597      51
```
Since the Middle East airstrips reference object 51, and the object table starts at file offset 546, then me.wld at file offset 546 + 51 = 597 goes from 0 to 1.

  ![Screenshot](Images/me597.png)

We previously fixed the mission table to accommodate 3 theaters, and now we need to add another. Recall the global settings area defined the theater using this bitmask.
```
  offset   setting   bit
  ---      ---       ---
  38       theater   libya, persian gulf, north cape, central europe, vietnam, middle east, desert storm, cuba, korea
```
So now the bitmask becomes 100111 in binary or 27 in hex. The unpacked start.exe executable we previously edited at offset BF2A now replaces the four 7s with 27s.

  ![Screenshot](Images/startBF2A_2.png)

How does this compare to TideGear's fix in the OpenNighthawk project? Perfect agreement - here's a snippet from fixes.c in that repo.
```
  /* D4, the program half. START's mission table (DGROUP 0A95h:11DA, 82
   * entries of 12 bytes) opens each entry with its theatre mask; entries 0-3,
   * the secret-airstrip landings and supply drops, carry 0002h, the Persian
   * Gulf alone. At START's entry, once LZEXE has unpacked it and before any
   * of its own code runs, the four become 0027h: Libya, the Gulf, North Cape
   * and the Middle East, the theatres whose world data carries airstrips.
   * START is loaded afresh after every flight, so this runs each time. The
   * original instruction then runs as it would have. */
      { "D4", "START.EXE", START_47304, 0x0000, 0x8EDC, fix_d4_table, "START's entry: airstrip mission masks" },

  /* D4, the world half (the Reimp's src/core/world.c, by file offset): the
   * airstrip object's class byte, 0 in Libya, the Middle East and North
   * Cape, becomes 1 as in the Gulf; North Cape's two airstrips gain flag
   * bit 0, which the flight engine needs to credit a landing. */
  static const data_fix DATA[] = {
      { "D4", "LB.WLD", 2159, 0x53A, 0x00, 0x01 },
      { "D4", "ME.WLD", 2146, 0x597, 0x00, 0x01 },
      { "D4", "NC.WLD", 2383, 0x607, 0x00, 0x01 },
      { "D4", "NC.WLD", 2383, 0x1F1, 0x08, 0x09 },
      { "D4", "NC.WLD", 2383, 0x201, 0x08, 0x09 },
  };
```


### Credit for supply drops

Supply drop missions are broken in F-117A - you can't get credit for completing them. TideGear fixes the issue via this snippet.
```
  /* D5. VGAME's impact gate at 0x06D1C admits weapon types 1Eh, 1Dh and 1Ch;
   * anything else reaches the jmp at 0x6D2E to the skip at 0x6EBB. A supply
   * drop is type 26h, so the credit path at 0x6E4C - which tests for 26h
   * itself, at 0x6D35 - never runs. The fix lets 26h continue to 0x6D31 as
   * the three admitted types do; every other type still takes the jmp. */
  static int fix_d5(machine_t *m)
  {
      cpu_t *c = &m->cpu;
      const uint16_t type = seg_read16(c, c->seg[S_SS], (uint16_t)(c->r[R_BP] - 0x12));
      c->op_cs = c->seg[S_CS];
      c->op_ip = c->ip;
      c->ip = type == 0x26 ? 0x6D31 : 0x6EBB;
      c->icount++;                     /* the one instruction it replaces */
      return 1;
  }
```
While this works for the architecture of the OpenNighthawk project, I propose to patch the executable directly, based on my own analysis of the real issue. To accomplish this, I'll make use of the repos I introduced at the beginning of Part 5: f19re and F117-2.

The f19re project (by xor2003) is the companion project to the [f15se2-re](https://github.com/neuviemeporte/f15se2-re) reverse engineering effort started by neuviemeporte. Neuviemeporte created the tooling which essentially allowed for a near byte-for-byte recreation of the executable binary, and thus the source code which generates such a binary is generally quite good. This tooling was carried over to the f19re project, so we will be studying this as the reference code. In contrast, the F117-2 project (by kylofon) is an independent decompilation project, and we will use the source code there for a comparative analysis of what changed from F-19 to F-117A. In particular, we are interested in why the supply drop missions worked in F-19, but not in F-117A.

Let's start by examining the structures related to the weapon systems in F-19. In the file stubs.c, we have a Missile definition, which is used in the frontend weapon selection screen.
```
  struct Missile { char shortName[10]; char longName[12];
                   int16 specIndex; int16 weaponCategory; };

  struct Missile missiles[20] = {        /* @0x4EFE 26B records — oracle init */
      {"AIM-9M",  "Sidewinder", 0x17, 4}, {"AIM-120", "AMRAAM",    0x16, 3},
      {"AGM-88A", "HARM",       0x18, 1}, {"P3 ASM",  "Penguin",   0x19, 2},
      {"AGM-86A", "Harpoon",    0x1A, 1}, {"AGM-65D", "Maverick",  0x1B, 2},
      {"GBU-12",  "Paveway",    0x1C, 2}, {"Mk 20",   "Rockeye",   0x1D, 2},
      {"Dndl",    "Durandal",   0x1D, 2}, {"Mk 82-0", "Slick",     0x1E, 3},
      {"Mk 82-1", "Snakeye",    0x1D, 3}, {"Mk 20",   "Rockeye II",0x1C, 2},
      {"Mk 122",  "Fireeye",    0x1E, 2}, {"CBU-72",  "Fuel-Air",  0x1C, 2},
      {"Mk 35",   "IN Cluster", 0x1D, 2}, {"ISC B-1", "Minelets",  0x1D, 1},
      {"135 mm",  "Camera",     -1,   1}, {"1900lbs", "Extra Fuel",-2,   1},
      {"20 mm",   "Guns",        0,   1}, {"Special", "Equip",     0x26, 1}};
```
Notice how the weapon order in the array matches the order in the frontend. Next, in the same file, we have the Sam definition, which gives us the weapon characteristics.
```
  struct Sam { char name[8]; int16 lockRange, maxSpeed, weaponClass, turnRate, modelId; };

  struct Sam sams[39] = {                /* @0x4C36 18B records — oracle init */
      {"None",   0,   0,    0, 1, 19}, {"SA-2",  125, 2000, 1, 4, 19},
      {"SA-5",   150, 1800, 1, 1, 19}, {"SA-8B",  65, 1200, 2, 3, 19},
      {"SA-10",  125, 1800, 3, 2, 19}, {"SA-11", 100, 1500, 2, 3, 19},
      {"SA-12",  150, 2000, 3, 2, 19}, {"SA-13",  65,  900, 0, 4, 19},
      {"SA-N-4", 30,  1200, 2, 3, 19}, {"SA-N-5", 30,  900,-1, 4, 19},
      {"SA-N-6", 125, 1800, 3, 2, 19}, {"SA-N-7", 100, 1500, 2, 3, 19},
      {"Hawk",   125, 900,  2, 3, 19}, {"Rapier", 65, 1200, 2, 4, 19},
      {"Tiger",  30,  900,  1, 3, 19}, {"Seacat", 30,  900, 1, 3, 19},
      {"AA-2",   14,  1500,-1, 4, 19}, {"AA-8",   12, 1800, 0, 5, 19},
      {"AA-6",   50,  2400, 2, 2, 19}, {"AA-7",   34, 1800, 2, 2, 19},
      {"AA-9",   82,  2000, 2, 3, 19}, {"AA-10",  64, 2000, 3, 4, 19},
      {"AIM120", 32,  2400, 7, 4, 1},  {"AIM-9",  17, 2000, 7, 8, 1},
      {"HARM",   20,  1200, 4, 2, 1},  {"Penguin",32,  500, 5, 2, 19},
      {"Harpoon",60,  500,  5, 2, 19}, {"AGM-65", 32,  800, 6, 2, 13},
      {"LGBOMB", 10,  0, 0x1C, 2, 15}, {"RTBOMB", 0,   0, x1D, 2, 15},
      {"FFBOMB", 0,   0, 0x1E, 2, 15}, {"AIM-7W", 44, 2400, 2, 4, 1},
      {"AIM-9W", 12,  2000, 0, 5, 1},  {"SA-14",  16,  900, 0, 5, 1},
      {"AA-6",   50,  2400,-1, 2, 19}, {"AA-7",   34, 1800,-1, 2, 19},
      {"AA-9",   82,  2000,-1, 3, 19}, {"AA-10",  64, 2000, 0, 4, 19},
      {"Equip.", 0,   0, 0x1D, 0, 14},
  };
```
Notice this list includes all simulated weapons in the game, including enemy weapons, not just the user selectable ones. How does the Missile table relate to Sam table? When you select a weapon from the frontend Missile table, the specIndex (third) column points to a particular weapon profile in the Sam table. For example, suppose we selected a Sidewinder missile in the frontend. This means we must consult weapon profile 0x17 in the Sam table. Checking index 0x17, we find that entry does indeed contain a weapon profile for AIM-9.

Also notice in the Sam table, there are 3 entries with generic names LGBOMB, RTBOMB, and FFBOMB, at indexes 0x1C, 0x1D, and 0x1E respectively. These represent attack profiles for the following weapon categories: laser-guided bombs, retarded bombs, and free-fall bombs. For example, the Paveway, Rockeye II, and Fuel-Air bombs all point to specIndex 0x1C, meaning they are all laser-guided bombs. Similarly, the Rockeye, Durandal, Snakeye, IN Cluster, and Minelets all point to specIndex 0x1D, which are retarded bombs. Lastly, the Slick and Fireeye point to specIndex 0x1E, which are free-fall bombs.

What about the Special Equip, which is used in the secret airstrip missions, with a specIndex of 0x26? Checking index 0x26 in the Sam table, we see that it's the last entry of the table, with a lockRange of zero, maxSpeed of zero, and weaponClass of 0x1D - meaning you deploy it like a retarded bomb. A quick inspection of the fourth column of the Sam table reveals only 4 weapon entries that have a weaponClass within the 0x1C to 0x1E range: LGBOMB, RTBOMB, FFBOMB, and Equip. In other words, these 4 weapon profiles can be grouped into 3 distinct classes. We will come back to this point later.

Lastly, we have a Projectile definition. The game simulates a maximum of 12 projectiles in the air at once (friendly and enemy combined). Given a Projectile, specIdx points to the Sam table, and weaponIdx points to the Missile table.
```
  struct Projectile { int16 mapX, mapY, alt, speed, worldX, worldY, worldZ, ttl, specIdx, weaponIdx, targetLock, targetRef; };

  struct Projectile g_projectiles[12];   /* @0x5422: stride 0x18 guided-weapon slots */
```

With the definitions out of the way, let's check the binary data in the executables to make sure it matches what we see in the code. Here is the Missile table for F-19, followed by the same for F-117A. For the most part, not much has changed except the order of the last 2 entries. The important thing is that the Special Equip specIndex is 0x26 for both games.

  ![Screenshot](Images/mis.f19.png)

  ![Screenshot](Images/mis.f17.png)

Next we have the Sam table for F-19, followed by the same for F-117A. Again, not much has changed except a new enemy weapon profile was added to the end of the list. More importantly, the same 4 profiles are grouped into the same weaponClass as before.

  ![Screenshot](Images/sam.f19.png)

  ![Screenshot](Images/sam.f17.png)

Armed with the weapon structure knowledge from above, let's delve into what actually happens when you fire a weapon. When you fire a weapon, a simulation object is spawned and added to one of the projectile slots. In the f19re source file egcombat.c at address 0x6c66, the projectiles are checked against their targets to register a hit, if any.
```
  /* ==== seg000:0x6c66 ==== */
  void updateThreatTargeting(void) {
      int16 lockedn, acqk, wpXb, aimYa, ringb, wpYb;
      uint16 beste, disto;
      int16 bestIdxa, speci, wpn, stepi, slotd, deltal, scanb, foundk,
            bearn, modec, e0d, tileXc, tileYc, viewXg, viewYg, u0f,
            storeIdxj, alt0k;

      /*stuff*/

      for (slotd = 0; slotd < 12; slotd++) {
          if (g_projectiles[slotd].ttl != 0) {
              speci = g_projectiles[slotd].specIdx;
              lockedn = 0;
              aimYa = 0;
              modec = sams[speci].weaponClass;
```
In this code snippet, notice that speci = g_projectiles[slotd].specIdx, and that modec = sams[speci].weaponClass. For the purposes of this analysis, let's rename the local variables speci to specIndex and modec to weaponClass, so that it's clear what each one is for.
```
              specIndex = g_projectiles[slotd].specIdx;
              weaponClass = sams[speci].weaponClass;

      /*stuff*/

              if (g_projectiles[slotd].alt < 0 || g_projClipFlag != 0) {
                  g_hitMapX = g_projectiles[slotd].mapX;
                  g_hitMapY = g_projectiles[slotd].mapY;
                  g_hitAlt = g_projectiles[slotd].alt;
                  g_hitEffectTimer = -3;
                  g_projectiles[slotd].ttl = 0;
                  strcpy(strBuf, missiles[g_projectiles[slotd].weaponIdx].longName);
                  if (weaponClass == 0x1E || weaponClass == 0x1D || weaponClass == 0x1C) {
                      {   /* pjbase is a codegen device: `register` commits si to the
                           * slotd*24 byte offset region-wide, so the original's
                           * [si+543x] index-form field accesses fall out instead of
                           * a folded &projectiles[slotd].weaponIdx pointer. */
                      register int16 pjbase = slotd * (int16)sizeof(struct Projectile);
                      if (*(int16 *)((char *)g_projectiles + pjbase + 16) == 0x26) {
                          goto cluster_imp;
```
Here we see that if the weaponClass is one of 0x1E, 0x1D, or 0x1C, check if the bomb hit something. In particular, if the expression ((char *)g_projectiles + pjbase + 16) == 0x26 is true, goto cluster_imp, which registers the impact. This expression can be written another way: if (specIndex == 0x26). Therefore we have found the check (in F-19) whether the dropped Special Equip has hit the target.

Now let's pivot to the F117-2 codebase. Here is the same code from the fl_weapons.c source file, with the same variable naming substitution included.
```
  /* 0000:671A wpn_proj_update_all */
  void wpn_proj_update_all(void)
  {
      memmove(DSP(0xB290), DSP(0xB2A2), 16);                                /* the scratch site record 0 is saved, BAD1 may overwrite it */
      hud_lamp_update(0, 0);
      hud_lamp_update(1, 0);
      hud_lamp_update(8, (U(0xDED6) != 0 && (DSB(0x3D60) & 1)) ? 0x11 : 3);
      u16 ax, ay;
      if (U(0x39B2) != 0) { ax = U(0x39AA); ay = U(0x39AC); }
      else { ax = U(0xC0A4); ay = U(0xC0B2); }
      s16 sk = S(0x3654);
      for (int i = 0; i < 12; i++) {
          u16 p = (u16)(PROJ_BASE + 0x1C * i);
          if (U(p + 0xE) == 0) continue;
          int lock = 0;
          u16 brg = 0, dist, tz;
          s16 specIndex = S(p + 0x10);
          u16 wp = (u16)(WPN_BASE + 0x12 * specIndex);
          s16 weaponClass = S(wp + 0xC);

      /*stuff*/

          /* ---- impact */
          if (S(p + 4) < 0 || DSB(0xC686)) {
              SETW(0xC0A0, U(p)); SETW(0xC0AA, U(p + 2)); SETW(0xC0B0, U(p + 4)); SETW(0x9D0C, 0xFFFA);
              SETW(p + 0xE, 0);
              mfd_tv_label();
              u16 sn = (u16)(0x366C + 0x1A * S(p + 0x12));
              fl_strcpy(0x9876, sn);
              if (specIndex == 0x1E || specIndex == 0x1D || specIndex == 0x1C) {               /* bombs: the object hit, the blast near the player */
                  snd_cue(5, 2);
                  fl_strcat(0x9876, 0x3E40);
                  int o = obj_find_at(U(0xC0A0), U(0xC0AA));
                  if (o != -1 && !(DSB((u16)(SITE_BASE + 16 * o + 8)) & 0x80)) {
                      u16 wo = U(0x9F10);
```
Wait a minute, why are we comparing specIndex to 0x1E, 0x1D, or 0x1C instead of weaponClass? This is exactly why supply drop missions in F-117A are broken. Essentially what happened was, the code was refactored and cleaned up a little, but weaponClass got accidentally replaced by specIndex in quite a number of places within this function. How can it be that this function works at all with an obvious mistake like that? The reason for that may be coincidence: the specIndex and weaponClass for LGBOMB both happen to be 0x1C. That is, index 0x1C of Sam table is the entry for LGBOMB. Furthermore, the weaponClass (fourth column) of LGBOMB specifies 0x1C. Thus for LGBOMB, specIndex and weaponClass are interchangeable. The same applies to RTBOMB (0x1D) and FFBOMB (0x1E). Therefore, this projectile update function still works for bombs with specIndex 0x1C to 0x1E. However, the Special Equip having specIndex 0x26 and weaponClass 0x1D, fails to trigger that part of the code, leading to the bug we see today.

To fix this bug, we should replace all the instances where specIndex is being compared against 0x1C, 0x1D, or 0x1E, and use weaponClass instead. However, this is not strictly necessary because as we've noted before, only 4 weapons profiles converge on those 3 weaponClass - the oddball one being Special Equip. Therefore the only instance that strictly needs fixing is specIndex == 0x1D, and replace it with weaponClass == 0x1D instead.


### Patching F-117A

Let's look at the decompiler view of F-117A. Here is the line we want to patch, specifically the part which reads iVar9 == 0x1d. This line corresponds to the disassembly view at 6bfe.

  ![Screenshot](Images/decomp_040.png)

  ![Screenshot](Images/decomp_041.png)

How is iVar9 initialized? It's initialized here, followed immediately by initializing iVar12. This corresponds to line 6f80: mov word ptr [bp + -0x10], ax.

  ![Screenshot](Images/decomp_042.png)

  ![Screenshot](Images/decomp_043.png)

  ![Screenshot](Images/decomp_044.png)

The initialization of iVar12 corresponds to line 6f8a: mov word ptr [bp + -0x22], ax.

  ![Screenshot](Images/decomp_045.png)

  ![Screenshot](Images/decomp_046.png)

So back to line 6bfe: cmp word ptr [bp + -0x10], 0x1d. This line needs to be patched to read: cmp word ptr [bp + -0x22], 0x1d. After patching, the decompiler window now shows iVar12 == 0x1d. If you hadn't guessed by now, iVar9 corresponds to specIndex and iVar12 corresponds to weaponClass.

  ![Screenshot](Images/decomp_047.png)

  ![Screenshot](Images/decomp_048.png)

For those of you who don't have Ghidra installed, the patch consists of changing 1 byte in vgame.exe at file offset 7600 from F0 to DE as shown here.

  ![Screenshot](Images/vgame7600.png)

Running the patched game allows me to get credit for the supply drop.

  ![Screenshot](Images/vgame_040.png)

  ![Screenshot](Images/vgame_041.png)


### Equipment malfunction

There's just one problem: the cargo appears to float across the landscape, carrying our forward momentum, instead of falling onto the target. To fix that, we will need to make it behave like RTBOMB after we hit the fire button. Here's the F-19 code to fire the weapon. Near the bottom, if the specIndex == 0x1D, point the weapon straight down and give it a non-zero speed (instead of our forward motion). What we would like to do here is replace it with weaponClass.
```
  /* ==== seg000:0x7ba0 ==== */
  void fireMissile(void) {
      int16 specIndex, tmp, weaponIdx, slot;

      /*stuff*/

      specIndex = missiles[weaponIdx].specIndex;

      /*stuff*/

      if (g_groundTargetLock >= 0 && sams[specIndex].weaponClass == 6)
          g_projectiles[slot].targetLock = g_groundTargetLock;
      if (g_groundTargetLock >= 0 && sams[specIndex].weaponClass == 5 && (g_planeTable[g_groundTargetLock].flags & 8))
          g_projectiles[slot].targetLock = g_groundTargetLock;
      if (specIndex == 0x1D) {
          g_projectiles[slot].worldY = 0xC000;
          g_projectiles[slot].speed = 1;
      }
```
Here is the same code in F-117A, which isn't formatted as nicely, but the idea is similar.
```
  /* 0000:753F wpn_release: the fire key: a store of the selected bay into the last free player slot 8..11, or fuel from a tank */
  void wpn_release(void)
  {

      /*stuff*/

      s16 specIndex = S(0x3678 + 0x1A * store);

      /*stuff*/

          s16 t = S(0x3D66);
          if (t >= 0) {
              if (U(0xE55C) != 0) {
                  s16 c = S(wp + 0xC);
                  if (c == 6 || (c == 4 && U(SITE_BASE + 16 * t + 6) != 0) || (c == 5 && obj_cls_ship(t))) {
                      SETW(p + 0x14, t); SETW(p + 0x18, U(SITE_BASE + 16 * t + 2)); SETW(p + 0x1A, U(SITE_BASE + 16 * t + 4));
                  }
              } else {
                  SETW(p + 0x14, 0xFFFF);
              }
          }
          if (specIndex == 0x1D) { SETW(p + 0xA, 0xC000); SETW(p + 6, 1); }
          SETW(0xB04C, sl);
```
And this is the corresponding disassembly.
```
                             LAB_1000_7702                                   XREF[1]:     1000:76f2(j)  
       1000:7702 83 3e 66        CMP        word ptr [0x3d66],0x0
                 3d 00
       1000:7707 7c 69           JL         LAB_1000_7772
       1000:7709 83 3e 5c        CMP        word ptr [0xe55c],0x0
                 e5 00
       1000:770e 74 58           JZ         LAB_1000_7768
       1000:7710 6b 5e fe 12     IMUL       BX,word ptr [BP + local_4],0x12
       1000:7714 83 bf 6e        CMP        word ptr [BX + 0x336e],0x6
                 33 06
       1000:7719 74 2c           JZ         LAB_1000_7747
       1000:771b 83 bf 6e        CMP        word ptr [BX + 0x336e],0x4
                 33 04
       1000:7720 75 0e           JNZ        LAB_1000_7730
       1000:7722 8b 1e 66 3d     MOV        BX,word ptr [0x3d66]
       1000:7726 c1 e3 04        SHL        BX,0x4
       1000:7729 83 bf a8        CMP        word ptr [BX + 0xb2a8],0x0
                 b2 00
       1000:772e 75 17           JNZ        LAB_1000_7747
                             LAB_1000_7730                                   XREF[1]:     1000:7720(j)  
       1000:7730 6b 5e fe 12     IMUL       BX,word ptr [BP + local_4],0x12
       1000:7734 83 bf 6e        CMP        word ptr [BX + 0x336e],0x5
                 33 05
       1000:7739 75 37           JNZ        LAB_1000_7772
       1000:773b ff 36 66 3d     PUSH       word ptr [0x3d66]
       1000:773f e8 6a 45        CALL       FUN_1000_bcac                                    undefined FUN_1000_bcac()
       1000:7742 5b              POP        BX
       1000:7743 0b c0           OR         AX,AX
       1000:7745 74 2b           JZ         LAB_1000_7772
                             LAB_1000_7747                                   XREF[2]:     1000:7719(j), 1000:772e(j)  
       1000:7747 8b 1e 66 3d     MOV        BX,word ptr [0x3d66]
       1000:774b 6b 76 f8 1c     IMUL       SI,word ptr [BP + local_a],0x1c
       1000:774f 89 9c 20 3c     MOV        word ptr [SI + 0x3c20],BX
       1000:7753 c1 e3 04        SHL        BX,0x4
       1000:7756 8b 87 a4 b2     MOV        AX,word ptr [BX + 0xb2a4]
       1000:775a 89 84 24 3c     MOV        word ptr [SI + 0x3c24],AX
       1000:775e 8b 87 a6 b2     MOV        AX,word ptr [BX + 0xb2a6]
       1000:7762 89 84 26 3c     MOV        word ptr [SI + 0x3c26],AX
       1000:7766 eb 0a           JMP        LAB_1000_7772
                             LAB_1000_7768                                   XREF[1]:     1000:770e(j)  
       1000:7768 6b 5e f8 1c     IMUL       BX,word ptr [BP + local_a],0x1c
       1000:776c c7 87 20        MOV        word ptr [BX + 0x3c20],0xffff
                 3c ff ff
                             LAB_1000_7772                                   XREF[4]:     1000:7707(j), 1000:7739(j), 
                                                                                          1000:7745(j), 1000:7766(j)  
       1000:7772 83 7e fe 1d     CMP        word ptr [BP + local_4],0x1d
       1000:7776 75 10           JNZ        LAB_1000_7788
       1000:7778 6b 5e f8 1c     IMUL       BX,word ptr [BP + local_a],0x1c
       1000:777c c7 87 16        MOV        word ptr [BX + 0x3c16],0xc000
                 3c 00 c0
       1000:7782 c7 87 12        MOV        word ptr [BX + 0x3c12],0x1
                 3c 01 00
                             LAB_1000_7788                                   XREF[1]:     1000:7776(j)  
       1000:7788 8b 46 f8        MOV        AX,word ptr [BP + local_a]
       1000:778b a3 4c b0        MOV        [0xb04c],AX
```
Let's rearrange the code bytes from 1000:7766 to 1000:7774 to check against weaponClass, taking into account all the cross referenced jumps into this section. The newly patched code looks like this.
```
       1000:7707 7c 5f           JL         LAB_1000_7768                   ; was 7c 69 (7772)
       ...
       1000:7739 75 2d           JNZ        LAB_1000_7768                   ; was 75 37 (7772)
       ...
       1000:7745 74 21           JZ         LAB_1000_7768                   ; was 74 2b (7772)
       ...
       1000:7766 90              NOP                                        ; was eb 0a (JMP 7772)
       1000:7767 90              NOP
                             LAB_1000_7768                                   XREF[4]:     1000:7707(j), 1000:770e(j),
                                                                                          1000:7739(j), 1000:7745(j)
       1000:7768 6b 5e fe 12     IMUL       BX,word ptr [BP + -0x2],0x12    ; was 6b 5e f8 1c
       1000:776c 83 bf 6e        CMP        word ptr [BX + 0x336e],0x1d     ; was c7 87 20 3c ff (part of MOV)
                 33 1d
       1000:7771 75 15           JNZ        LAB_1000_7788                   ; was ff 83 (part of MOV/CMP)
       1000:7773 eb 03           JMP        LAB_1000_7778                   ; was 7e fe (0x7775 + 0x03 = 0x7778)
```
Now all code paths lead to 7768, where we compare against weaponClass instead of specIndex, and we take into account fall throughs via NOPs and jumps. I've consolidated this into the following list of changes.
```
  1000:7707 (1 byte): 7C 69 → 7C 5F
  1000:7739 (1 byte): 75 37 → 75 2D
  1000:7745 (1 byte): 74 2B → 74 21
  1000:7766 (15 bytes):
      Original: EB 0A 6B 5E F8 1C C7 87 20 3C FF FF 83 7E FE
      Patched:  90 90 6B 5E FE 12 83 BF 6E 33 1D 75 15 EB 03
```


### Conclusion

Now we are ready - let's load up our patched game and see what happens. While maintaining level altitude above 500 ft, we drop the cargo when the HUD indicates it's time to do so.

  ![Screenshot](Images/vgame_042.png)

  ![Screenshot](Images/vgame_043.png)

  ![Screenshot](Images/vgame_044.png)

Equipment delivered - nice. See the Releases section for the patched files.
