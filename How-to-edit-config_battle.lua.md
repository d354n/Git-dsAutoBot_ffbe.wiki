# How to edit config_battle.lua

Start (dont change anything):

    BattleCreate(varActionName)
    BattleNextRoundWaitForm(varFormNameMainBattleEngaged)
    BattleEndRoundCriteria(critBattleResultArenaWonTop)

    BattleNewRound()
    BattleNewRoundExec(varActionExecuteDoIncBattleCount)
    BattleNewRoundExecVar(1)

Battle configuration:

Swipe Party4 From Center to Right
 
    BattleNewRoundExec(varActionExecuteDoSwipeLocation)
    BattleNewRoundExecVar(locBattleParty4Center)
    BattleNewRoundExecVar(locBattleParty4Right)

Find Magic Focus, if not found find Magic Focus, if not found then find Magic Curaja

    BattleNewRoundExec(varActionExecuteDoFindAndClickWithScroll)
    BattleNewRoundExecVar(locBattleMagicSwipeSrollDn01)  --dn01
    BattleNewRoundExecVar(locBattleMagicSwipeSrollDn02)  --dn02
    BattleNewRoundExecVar(locBattleMagicSwipeSrollUp01)  --up01
    BattleNewRoundExecVar(locBattleMagicSwipeSrollUp02)  --up025
    BattleNewRoundExecVar(0)  --delay between scroll
    BattleNewRoundExecVar(false)  --go top, search from top
    BattleNewRoundExecVar(5)  --max_scroll
    BattleNewRoundExecVar(picBtnBattleMagicFocus)  --itemtofind priority 1
    BattleNewRoundExecVar(picBtnBattleMagicFocus)  --itemtofind priority 2 if 1 maybe not found
    BattleNewRoundExecVar(picBtnBattleMagicCuraja)

Wait 1 second

    BattleNewRoundExec(varActionExecuteDoWait)
    BattleNewRoundExecVar(1)

Click Party4 Center

    BattleNewRoundExec(varActionExecuteDoClickLocation)
    BattleNewRoundExecVar(locBattleParty4Center)

Click Party4 Center

    BattleNewRoundExec(varActionExecuteDoClickLocation)
    BattleNewRoundExecVar(locBattleParty4Center)

Wait 5 second

    BattleNewRoundExec(varActionExecuteDoWait)
    BattleNewRoundExecVar(5)

