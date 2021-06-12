; FN game.48E3DD (Game.exe+8E3DD)
; called when hovering over any item in inventory
;
[...]
; END --------------------------



; FN game.48d1d0 (Game.exe+8D1D0)
; called when hovering over a set item in inventory
;
[...]
; END --------------------------



; START ------------------------
; FN game.4E6560
;
; called when hovering over a set item in inventory (eg called from game.48d1d0)
;
												; game_4E6560 (
												;   edx pUnit item
												;   ecx pUnit owner ?
												; )
push ebp
mov ebp,esp
push ecx
push esi
push edi
mov edi,edx 						;
test edi,edi 						;
mov esi,ecx 						;
je game.4E666A 					; if item == null
 								 				;   return

cmp [edi],4
jne game.4E666A 				; if item.eType != TYPE_ITEM
 												;   return

push edi
call game.627E70 				; quality = get_item_quality_627E70(item)

cmp eax,5
jne game.4E666A 				; if quality != ItemQuality.Set
 												;   return

push edi
call game.62A490 				; desc = get_set_item_description_62A490(item)

test eax,eax
je game.4E666A 					; if desc == null
 												;   return

movzx eax,byte[eax+87] 	;
sub eax,1 							;
push ebx
je game.4E660E 					; if desc.AddFunction == 1
 												;   goto: AddFunc1

sub eax,1 							;
jne game.4E6669 				; if desc.AddFunction == 2
 												; 	goto: AddFunc2

; J game.4E65AE (AddFunc2)
push 1
push edi
push esi
call game.62A370 				; setCompletionFlags = get_active_set_completion_flags_62A370(owner, item, true)
cmp eax,40 							;
jb game.4E65C0 					; if setCompletionFlags < 0x40
												;   goto: 4E65C0

xor eax,eax 						;
jmp game.4E65C7 				; setBonsuses = -1
												; goto: 4E65C7

; J game.4E65C0
mov eax,[eax*4+6DBD90] 	; setBonsuses = GLOBAL.SetBonuses[setCompletionFlags] - 1

; J game.4E65C7
lea ebx,[eax-1] 				;
xor esi,esi 						; bonusIdx = 0
test ebx,ebx
jle game.4E6669 				; if setBonuses <= 0
 												; 	goto: AddFunc2

jmp game.4E65E0

lea esp,[esp] 					;
lea ecx,[ecx] 					;

; J game.4E65E0
mov eax,[esi*4+6DBD70]  ; GLOBAL.SetBonuses2[bonusIdx]
mov ecx,[ebp+C] 				;
mov edx,[ebp+8] 				;
push 1
push 0
push 0
push eax
push 0
push ecx
mov ecx,edi
call game.4E60A0 				; game_4E60A0(
 												;   (ecx) pUnit item
 												;   (edx) ???
												;   pUnit item
												;   0
												;   GLOBAL.SetBonuses2[bonusIdx]
												;   0
												;   0
												;   1
 												; )
add esi,1
cmp esi,ebx
jl game.4E65E0
pop ebx
pop edi
pop esi
mov esp,ebp
pop ebp
ret 8

; J game.4E660E (AddFunc1)
push 0
push edi
push esi
call game.62A370
push edi
mov [ebp-4],eax
call game.62B3A0
mov ebx,eax
xor esi,esi
cmp esi,ebx
lea eax,[esi*4]
je game.4E6661
jle game.4E6634
add eax,FFFFFFFC
mov ecx,esi
mov edx,1
shl edx,cl
mov ecx,[ebp-4]
test ecx,edx
je game.4E6661
mov edx,[eax+6DBD70]
mov eax,[ebp+C]
push 1
push 0
push 0
push edx
mov edx,[ebp+8]
push 0
push eax
mov ecx,edi
call game.4E60A0
add esi,1
cmp esi,6
jl game.4E6624

; J game.4E6669
pop ebx
pop edi
pop esi
mov esp,ebp
pop ebp
ret 8
; END --------------------------




; START ------------------------
; GatewayAccess::UpdateGatewaysFromIni+111B20
; FN game.62A370
;
; called when hovering over a set item (not always)
; (sometimes requires to click on it)
;
; calculates the set completion flags for an item
; - only equipped/active/valid items are included
;
												; get_active_set_completion_flags_62A370 (
												; 	ebp+8  pUnit player
												;   ebp+C  pUnit item
												;   ebp+10 bool  include_item
												; )
push ebp
mov ebp, esp
mov ecx,[ebp+8]
test ecx,ecx
je game.62A396 					; if player == null
 												;   return 0

mov edx,[ebp+C]
test edx,edx
je game.62A396 					; if item == null
												;   return 0

mov eax,[edx]
cmp eax,4
jne game.62A396 				; if item.eType != TYPE_ITEM
 												;   return 0

mov eax,[edx+14]
test eax,eax
je game.62A396 					; if item.UnitData == null
 												;		return 0

mov eax,[eax]
cmp eax,5
je game.62A39C 					; if item.UnitData.Quality != ItemQuality.Set
												; 	return 0

; J game.62A396
xor eax,eax
pop ebp
ret C

push esi
mov esi,[ecx+60]
test esi,esi
jne game.62A3AB 				; if player.pInventory == null
 												; 	return 0

xor eax,eax
pop esi
pop ebp
ret C

; J game.62A3AB
push ebx
push edx
call game.629DA0 				; fileIndex = get_item_file_index_629DA0(item)
mov ecx,eax
call game.483440 				; itemDesc = get_set_item_description_483440(fileIndex)
mov ebx,eax
test ebx,ebx
je game.62A3CC 					; if itemDesc == null
 												; 	return 0

movsx ecx,[ebx+2C]
call game.483410 				; setDesc = get_set_description_483410(itemDesc.SetCode)
test eax,eax
jne game.62A3D4 				; if setDesc == null
	 											; 	return 0

; J game.62A3CC
pop ebx
xor eax,eax
pop esi
pop ebp
ret C

; J game.62A3D4
push edi
push esi
xor edi,edi 						; setCompletionFlags = None
call game.63B2C0 				; invItem = get_first_inventory_item_63B2C0(player.pInventory)
mov esi,eax
test esi,esi
je game.62A486 					; if invItem == null
 												;   return 0

; J game.62A3E7
push esi
call game.63E020 				; unknownD = game_63E020(invItem)

cmp eax,3 							;
jne game.62A476 				; if unknownD != 3
												;   goto 62A476

push esi
call game.63DFD0 				; // invItem2 is === invItem, if anything
                        ; invItem2 = get_item_if_is_item_63DFD0(invItem)
mov ecx,eax
test ecx,ecx
je game.62A476 					; if invItem2 == null
												;   goto 62A476

cmp [ecx],4 						;
jne game.62A476 				; if invItem2.eType != TYPE_ITEM
 												;   goto 62A476

cmp [ebp+10],0 					;
jne game.62A412 				; if include_item == false

cmp ecx,[ebp+C] 				;
je game.62A476 					;   if invItem2 == item
												;     goto 62A476

; J game.62A412
push ecx
call game.627E70 				; quality = get_item_quality_627E70(invItem2)
cmp eax,5          		  ;
jne game.62A476 				; if quality != ItemQuality.Set
 												;   goto 62A476

push game.6E1150
push 144E
push 4000 							;
push ecx
call game.6280A0 				; requirementsNotMet = item_has_item_flag_6280A0(
											  ;   invItem2
											  ;   ItemFlag.RequirementsNotMet
											  ;   144E
											  ;   game.6E1150
											  ; )
test eax,eax
jne game.62A476 				; if requirementsNotMet
 												;   goto 62A476

push game.6E1150
push 144F
push 100 								;
push ecx
call game.6280A0 				; noDurability = item_has_item_flag_6280A0(
												;   invItem2
												;   ItemFlag.NoDurability
											  ;   144E
											  ;   game.6E1150
												; )
test eax,eax
jne game.62A476 				; if noDurability
 												;   goto 62A476

push ecx
call game.629DA0 				; fileIndex = get_item_file_index_629DA0(invItem2)
mov ecx,eax
call game.483440 				; desc = get_set_item_description_483440(fileIndex)
test eax,eax
je game.62A476 					; if desc == null
 												;   goto 62A476

mov cx,short[eax+2C]
cmp cx,short[ebx+2C]
jne game.62A476 				; if desc.SetCode != itemDesc.SetCode
 												;   goto 62A476

mov cl,byte[eax+2E] 		;
mov edx,1 							;
shl edx,cl 							; setCompletionFlag = 1 << desc.SetPointerIndex
or edi,edx 							; setCompletionFlags |= setCompletionFlag

; J game.62A476
push esi 							 	;
call game.63DFA0 				; invItem = game_63DFA0(invItem)
mov esi,eax
test esi,esi 						;
jne game.62A3E7 				; if invItem != null
 												;   goto 62A3E7

mov eax,edi 						; return setCompletionFlags
pop edi
pop ebx
pop esi
pop ebp
ret C
; END --------------------------




; START ------------------------
; FN game.627E70
;
; returns quality of item
;
												; get_item_quality_627E70 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
test eax,eax
je game.627E8C 					; if item == null
 												;   return ItemQuality.Normal

cmp [eax],4
jne game.627E8C 				; if item.eType != TYPE_ITEM
 												;   return ItemQuality.Normal

mov eax,[eax+14]
test eax,eax
je game.627E8C 					; if item.UnitData == null
 												;   return ItemQuality.Normal

mov eax,[eax]
pop ebp
ret 4 									; return item.UnitData.Quality

; J game.627E8C
mov eax,2
pop ebp
ret 4
; END --------------------------



; START ------------------------
; FN game.62A490
;
												; get_set_item_description_62A490 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
test eax,eax
je game.62A4D5 					; if item == null
 												;   return 0

mov ecx,[eax]
cmp ecx,4
jne game.62A4D5 				; if item.eType != TYPE_ITEM
 												;   return 0

mov ecx,[eax+14]
test ecx,ecx
je game.62A4D5        	; if item.UnitData == null
 												;   return 0


cmp [ecx],5
jne game.62A4D5 				; if item.UnitData.Quality != ItemQuality.Set
 												;   return 0

push eax
call game.629DA0 				; fileIndex = get_item_file_index_629DA0(item)
test eax,eax
jl game.62A4D5 					; if fileIndex < 0
 												;   return 0

mov ecx,[744304]
cmp eax,[ecx+C1C]
jge game.62A4D5 				; if fileIndex >= D2GlobalData.SetItemDescriptionCount
												;   return 0

imul eax,eax,1B8
add eax,[ecx+C18] 			; return D2GlobalData.SetItemDescriptions[fileIndex]
pop ebp
ret 4

; J game.62A4D5
xor eax,eax
pop ebp
ret 4
; END --------------------------



; START ------------------------
; FN game.629DA0
;
												; get_item_file_index_629DA0 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp, esp
mov eax,[ebp+8]
test eax,eax
jne game.629DC9 				; if item == null
 												;   raise ERROR 1070

push 1070 							;
; J game.629DAF
call game.408090
push eax
push game.6CC837
call game.408A60
add esp,C
push FFFFFFFF
call game.681E09

; J game.629DC9
cmp [eax],4
je game.629DD5 					; if item.eType != TYPE_ITEM
 												;   raise ERROR 1071

push 1071
jmp game.629DAF 				;

; J game.629DD5
mov eax,[eax+14]
test eax,eax
jne game.629DE3 				; if item.UnitData == null
 												; 	raise ERROR 1073

push 1073 							;
jmp game.629DAF

mov eax,[eax+28] 				; return item.UnitData.FileIndex
pop ebp
ret 4
; END --------------------------



; START ------------------------
; FN game.483440
;
												; get_set_item_description_483440 (
												;   eax int fileIndex
												; )
mov eax,ecx
test eax,eax
jl game.483461 					; if fileIndex < 0
 												;   return 0

mov ecx,[744304]
cmp eax,[ecx+C1C]
jge game.483461 				; if fileIndex >= D2GlobalData.SetItemDescriptionCount
 												;   return 0

imul eax,eax,1B8
add eax,[ecx+C18]
ret 										; return D2GlobalData.SetItemDescriptions[fileIndex]

xor eax,eax
ret
; END --------------------------



; START ------------------------
; FN game.483410
;
												; get_set_description_483410 (
												;   eax int setCode
												; )
mov eax,eax
test eax,eax
jl game.483431 					; if setCode < 0
	 											;   return 0

mov ecx,[744304]
cmp eax,[ecx+C10]
jge game.483431 				; if setCode >= D2GlobalData.SetDescriptionCount
 												;   return 0

imul eax,eax,128
add eax,[ecx+C0C] 			; return D2GlobalData.SetDescriptions[setCode]
ret

xor eax,eax
ret
; END --------------------------




; START ------------------------
; FN game.63B2C0
;
												; get_first_inventory_item_63B2C0 (
												;   ebp+8 pInventory inventory
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8] 				;
test eax,eax
jne game.63B2D0 				; if inventory == null
 												;   return 0

xor eax,eax
pop ebp
ret 4

cmp [eax],01020304
jne game.63B2CA 				; if inventory.dwInvStamp != 01020304
 												;   return 0

mov eax,[eax+C] 				; return inventory.pFirstItem
pop ebp
ret 4
; END --------------------------




; START ------------------------
; FN game.63E020
;
												; game_63E020 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp,esp
mov ecx,[ebp+8]
test ecx,ecx
jne game.63E030 				; if item == null
 												;   return 0

xor eax,eax
pop ebp
ret 4

mov eax,[ecx]
cmp eax,4
jne game.63E02A 				; if item.eType != TYPE_ITEM
 												;   return 0

mov eax,[ecx+14]
test eax,eax
je game.63E02A 					; if item.UnitData == null
 												;   return 0

add eax,5C 							; // unsure:
je game.63E02A 					; if item.UnitData.pNodeOwnerInventory == null
												;   return 0

movsx eax,byte[eax+D] 	; return item.UnitData.pNodeOwnerInventory.unknown_D
pop ebp
ret 4
; END --------------------------




; START ------------------------
; FN game.63DFA0
;
												; game_63DFA0 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp,esp
mov ecx,[ebp+8] 				;
test ecx,ecx						; if item == null
												;   return 0
jne game.63DFB0
xor eax,eax
pop ebp
ret 4

mov eax,[ecx] 					;
cmp eax,4 							;
jne game.63DFAA 				; if item.eType != TYPE_ITEM
 												;   return 0

mov eax,[ecx+14]
test eax,eax
je game.63DFAA 					; if item.UnitData == null
 												;   return 0

add eax,5C
je game.63DFAA 					; // unsure:
						   					; if item.UnitData.pNodeOwnerInventory == null
												;   return 0

mov eax,[eax+8] 				; return item.UnitData.pNodeOwnerInventory.unknown_unit_ptr_8
pop ebp
ret 4
; END --------------------------




; START ------------------------
; FN game.63DFD0
;
; called from game.62A370 when unknown_D == 3
;
												; get_item_if_is_item_63DFD0 (
												;   ebp+8 pUnit unit
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
test eax,eax
jne game.63DFDE 				; if unit == null
							 					;   return 0

pop ebp
ret 4

mov ecx,[eax] 					;
xor edx,edx
cmp ecx,4 							;

setne dl 								; if unit.eType != TYPE_ITEM
 												;   return 0
 												;
 												; return unit

sub edx,1 							;
and eax,edx 						;
pop ebp
ret 4
; END --------------------------




; START ------------------------
; FN game.4E60A0
;
												; game_4E60A0 (
 												;   ecx    pUnit     item
 												;   edx    ???       unknownEdx
												;   ebp+8  pUnit     item        ()
												;   ebp+C  ???       unknownArg1 (0)
												;   ebp+10 SetBonus2 ???  (GLOBAL.SetBonuses2[bonusIdx])
												;   ebp+14 ???       unknownArg2 (0)
												;   ebp+18 ???       unknownArg3 (0)
												;   ebp+1C ???       unknownArg4 (1)
												; )
push ebp
mov ebp,esp
mov eax,12B8
call game.6831B0 				; game_6831B0(
												;   (eax) 12B8
												; )
push ebx
mov ebx,ecx 						;
push esi
push edi

xor eax,eax 						; // eax = val
mov ecx,40 							; // ecx = len
lea edi,[ebp-118] 			; // edi = address of where to write
rep stosd 							; // write a 40 len str. to address

mov esi,edx
mov ecx,40
lea edi,[ebp-2C0]
push ebx
mov [ebp-4],esi 				;
mov [ebp-10],ebx
rep stosd

call game.62B400 				; itemType = get_item_type_by_item_62B400(item)
cmp eax,B
jne game.4E60F6 				; if itemType != ItemType.Unknown_0B
												;   goto: 4E60F6

push esi 								; // begin not analyzed
push ebx
mov eax,game.72D6C0
call game.4E5E90
pop edi
pop esi
pop ebx
mov esp,ebp
pop ebp
ret 18 									; // end not analyzed

; J game.4E60F6
mov eax,[ebp+18] 				; unknownArg3
mov ecx,[ebp+10] 				; SetBonus2
push eax
push ecx
push ebx
call game.6257D0 				; statlist = get_item_statlist_by_set_state_6257D0(item, SetBonus2, unknownArg3)
mov esi,eax
test esi,esi
je game.4E63FE 					; if statlist == null
												;   return 0

test ebx,ebx
jne game.4E611C 				; if item == null

or edx,FFFFFFFF 				;   __unknown_C = -1 // __unknown_C
lea ecx,[ebx+6] 				;   eType = 6 // eType
xor eax,eax 						;   pMempool = 0 // pMempool
jmp game.4E6124 				; else

; J game.4E611C
mov edx,[ebx+C] 				;   __unknown_C = item.__unknown_C
mov ecx,[ebx] 					;   eType = item.eType
mov eax,[ebx+8] 				;   pMempool = item.pMempool

; J game.4E6124
push edx
push ecx
push 0
push 0
push eax
call game.6251F0 				; game_6251F0(
												;   pMempool
												;   0
												;   0
												;   eType
												;   __unknown_C
												; )
mov edi,eax
push esi
push edi
mov [ebp-8],edi
call game.6274F0

; END --------------------------




; START ------------------------
; FN game.6831B0
;
												; game_6831B0 (
												;   (eax)
												; )
push ecx
lea ecx,[esp+4]
sub ecx,eax
sbb eax,eax
not eax
and ecx,eax
mov eax,esp
and eax,FFFFF000
cmp ecx,eax
jb game.6831D2
mov eax,ecx
pop ecx
xchg esp,eax
mov eax,[eax]
mov [esp],eax
ret
sub eax,1000
test [eax],eax
jmp game.6831C4
push ebp
mov ebp,esp
sub esp,20
push ebx
xor ebx,ebx
cmp [ebp+10],ebx
jne game.683206
call game.6896AD
push ebx
push ebx
push ebx
push ebx
push ebx
mov [eax],16
call game.689635
add esp,14
or eax,FFFFFFFF
jmp game.683285
mov ecx,[ebp+C]
cmp ecx,ebx
push esi
mov esi,[ebp+8]
je game.683232
cmp esi,ebx
jne game.683232
call game.6896AD
push ebx
push ebx
push ebx
push ebx
push ebx
mov [eax],16
call game.689635
add esp,14
or eax,FFFFFFFF
jmp game.683284
mov eax,7FFFFFFF
cmp ecx,eax
mov [ebp-1C],eax
ja game.683241
mov [ebp-1C],ecx
push edi
lea eax,[ebp+14]
push eax
push ebx
push [ebp+10]
lea eax,[ebp-20]
push eax
mov [ebp-14],42
mov [ebp-18],esi
mov [ebp-20],esi
call game.68B5A3
add esp,10
cmp esi,ebx
mov edi,eax
je game.683283
dec [ebp-1C]
js game.683275
mov eax,[ebp-20]
mov byte[eax],bl
jmp game.683281
lea eax,[ebp-20]
push eax
push ebx
call game.68ABAC
pop ecx
pop ecx
mov eax,edi
pop edi
pop esi
pop ebx
leave
ret
; END --------------------------




; START ------------------------
; FN game.62B400
;
												; get_item_type_by_item_62B400 (
												;   ebp+8 pUnit item
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
test eax,eax
jne game.62B429 				; if item == null
												;   raise ERROR 67D
push 67D
call game.408090
push eax
push game.6CC837
call game.408A60
add esp,C
push FFFFFFFF
call game.681E09

; J game.62B429
cmp [eax],4
je game.62B434 					; if item.eType != TYPE_ITEM
 												;   return 0

xor eax,eax
pop ebp
ret 4

mov eax,[eax+4]
push eax
call game.628700 				; return get_item_type_by_class_628700(item.eClass)
pop ebp
ret 4
; END --------------------------



; START ------------------------
; FN game.628700
;
												; get_item_type_by_class_628700 (
												;   ebp+8 int eClass
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
push eax
call game.6335F0 				; itemDesc = get_item_description_by_class_6335F0(eClass)
test eax,eax
jne game.62872F 				; if itemDesc == null
												;   raise ERROR 68D

push 68D
call game.408090
push eax
push game.6CC837
call game.408A60
add esp,C
push FFFFFFFF
call game.681E09

movsx eax,[eax+11E] 		; return (int)ItemType
pop ebp
ret 4
; END --------------------------



; START ------------------------
; FN game.6335F0
;
												; get_item_description_by_class_6335F0 (
												;   ebp+8 int eClass
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8]
cmp eax,[96CA58] 				; if eClass >= GLOBAL.ItemDescriptions.Length
jb game.633604 					;   return 0
xor eax,eax
pop ebp
ret 4

mov ecx,[96CA5C] 				;
test ecx,ecx
jne game.63362D 				; if GLOBAL.ItemDescriptions.Memory == null
												;   raise ERROR 1EF

push 1EF
call game.408090
push eax
push game.6CC837
call game.408A60
add esp,C
push FFFFFFFF
call game.681E09

imul eax,eax,1A8
add eax,ecx 						; return GLOBAL.ItemDescriptions.Memory[eClass]
pop ebp
ret 4
; END --------------------------




; START ------------------------
; FN game.6257D0
;
												; get_item_statlist_by_set_state_6257D0 (
												;   ebp+8  pUnit     item
												;   ebp+C  SetBonus2 ...         ()
												;   ebp+10 ???       unknownArg3 () some flag
												; )
push ebp
mov ebp,esp
mov eax,[ebp+8] 				;
mov ecx,[eax+5C] 				;
test ecx,ecx
je game.625819 					; if item.StatListNode == null
												;   return 0

test [ecx+10],80000000 	;
je game.625819 					; if not item.StatListNode.ListFlags & HasCompleteStats
												;   return 0

mov edx,[ebp+10] 				;
test edx,2000
mov eax,[ecx+3C] 				; list = item.StatListNode.pMyLastList
je game.6257FD 					; if unknownArg3 & 2000

mov eax,[ecx+40] 				;   list = item.StatListNode.pMyStats
and edx,FFFFDFFF				;   unknownArg3 &= FFFDFFF // unset 2000 flag

; J game.6257FD
test eax,eax
je game.625819 					; if list == null
												;   return 0

mov ecx,[ebp+C]

; J game.625804
cmp [eax+14],ecx 				;
jne game.625812 				; if list.State != SetBonus2
 												; 	goto: 625812

test edx,edx
je game.62581B 					; if unknownArg3 == 0
												;   return list

test [eax+10],edx
jne game.62581B 				; if unknownArg3 == list.ListFlags
												;  	return list

; J game.625812
mov eax,[eax+2C] 				; list = list.PreviousList
test eax,eax 						;
jne game.625804 				; if list != null
												;		goto: 625804

; J game.625819
xor eax,eax 						; return 0

; J game.62581B
pop ebp
ret C
; END --------------------------



; START ------------------------
; FN game.6251F0
;
												; game_6251F0 (
												;   ebp+8  pMempool mempool     (pMempool)
												;   ebp+C  int(?)   unknownArg2 (0x0)
												;   ebp+10 int(?)   unknownArg3 (0x0)
												;   ebp+14 int      unknownArg4 (eType)
												;   ebp+18 int(?)   unknownArg5 (__unknown_C)
												; )
push ebp
mov ebp,esp
push esi
push edi
mov edi,[ebp+8]
push 0
push 56A
push game.6E90A4
mov edx,3C
mov ecx,edi
call game.40B430 				; game_40B430(
												;   mempool
												;   0x3C
												;   game.6E90A4
												;   0x56A
												;   0x0
												; )
push 3C
mov esi,eax
push 0
push esi
call game.681EF0 				; game_681EF0(
												;
												; )

; END --------------------------



; START ------------------------
; FN game.40B430
;
												; game_40B430 (
												;   ecx    pMempool unknownMempool
												;   edx    int      unknownInt  (0x3C)
												;   ebp+8  addr     unknownArg1 (game.6E90A4)
												;   ebp+C  int      unknownInt2 (0x56A)
												;   ebp+10 int(?)   unknownArg3 (0x0)
												; )
push ebp
mov ebp,esp
push ebx
mov ebx,[ebp+8]					; unknownArg1
mov eax,ecx 						; unknownMempool
mov ecx,[708000] 				; globalVal1 ([1|0]?)
push esi
push edi
mov edi,[ebp+C] 				; unknownInt2
neg ecx 								; // -1 (cf set) | 0
push edi 								;
sbb ecx,ecx 						; // 0xFFFFFFFF 0x00000000
push ebx
and ecx,eax 					  ; if globalVal1 == 0
												;   pMempool = 0

call game.40A080 				; retval = game_40A080(
												;   ecx   pMempool
												;   edx   unknownInt
												;   ebp+8 unknownArg1
												;   ebp+C unknownInt2
												; )
mov esi,eax
test esi,esi 						;
jne game.40B46A 				; if retval == 0

push game.6CC837 				;
push edi
push ebx
push 2
call game.408900 				;   game_408900 (
												;     2
												;     ebx
												;     edi
												;     game.6CC837
												;   )

add esp,10
mov eax,esi 						;

; J game.40B46A
pop edi 								; return retval
pop esi
pop ebx
pop ebp
ret C
; END --------------------------

