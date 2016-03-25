//======Name========================================
// Armor Awakening NPC
//======Version=====================================
// 1.0
//======Author(s)===================================
// Sandbox
//======Comments====================================
// In loving memory of AstralRO
//==================================================

prontera,147,167,5	script	Shaulu	448,{

mes .npcName$;
mes "Olá, eu sou ^DD0000Saulo Júlio^000000 mas pode me chamar de Saulo, e artesão e afins.";
mes "I can appraise your armor to awaken the true power that it possess!";
mes "It will cost you ^0000FF10 Mithril Coins^000000 to awaken an item.";
//Edit to the pricing that you want to manually edit everything, use the replace function of your text editor (Ctrl+H) find: 674, replace: <new item id requirement>
menu "Whoa!? Let me try it!",Lawake,"How does that work?",Lhelp;

Lawake:
	next;
	mes .npcName$;
	mes "Choose from your armors below..";
	if(getequipisequiped(EQI_ARMOR)) set .m1$,getequipname(EQI_ARMOR);
	else set .m1$,"none";
	if(getequipisequiped(EQI_GARMENT)) set .m2$,getequipname(EQI_GARMENT);
	else set .m2$,"none";
	if(getequipisequiped(EQI_SHOES)) set .m3$,getequipname(EQI_SHOES);
	else set .m3$,"none";

	menu .m1$,Lr1,.m2$,Lr2,.m3$,Lr3;

Lr1:
	next;
	mes .npcName$;
	mes "Alright, Let's see what I can do!";
	mes "By the way, you can only awaken it once unless you have a ^0000FFRe-Awakening Scroll^000000.";
	menu "Lets do it!",-;
	next;
	if(!getequipisequiped(EQI_ARMOR)) goto Lnoeqp;
	if(countitem(674) < 10) goto Lnenough;
	set @refine,getequiprefinerycnt(EQI_ARMOR);
	set @item,getequipid(EQI_ARMOR);
	if(countitem(@item) > 1) goto Lmore1;
	set @card,getequipcardid(EQI_ARMOR,0);
	set @card1,getequipcardid(EQI_ARMOR,2);
	set @card2,getequipcardid(EQI_ARMOR,3);
	
	if(getequipcardid(EQI_ARMOR,3) > 0) {

		mes .npcName$;
		mes "This item has already been awakened, do you want to re-awaken it?";
		menu "Yes please.",-;
		next;
		if(countitem(29996) < 1) { //Edit the item ID of your OWN awakening scroll..
		mes .npcName$;
		mes "You need an awakening scroll in order to continue!";
		close;
		}
		delitem 29996,1; //Edit this line to match your own item id

	}
	goto Lstats;

Lr2:
	next;
	mes .npcName$;
	mes "It will cost you ^0000FF10 Mithril Coins^000000 to awaken this item.";
	next;
	mes .npcName$;
	mes "Alright, Let's see what I can do!";
	mes "By the way, you can only awaken it once unless you have a ^0000FFRe-Awakening Scroll^000000.";
	menu "Lets do it!",-;
	next;
	if(!getequipisequiped(EQI_GARMENT)) goto Lnoeqp;
	if(countitem(674) < 10) goto Lnenough;
	set @refine,getequiprefinerycnt(EQI_GARMENT);
	set @item,getequipid(EQI_GARMENT);
	if(countitem(@item) > 1) goto Lmore1;
	set @card,getequipcardid(EQI_GARMENT,0);
	set @card1,getequipcardid(EQI_GARMENT,2);
	set @card2,getequipcardid(EQI_GARMENT,3);

	if(getequipcardid(EQI_GARMENT,3) > 0) {
		mes .npcName$;
		mes "This item has already been awakened, do you want to re-awaken it?";
		menu "Yes please.",-;
		next;
		if(countitem(29996) < 1) {
		mes .npcName$;
		mes "You need an awakening scroll in order to continue!";
		close;
		}
		delitem 29996,1;

	}
	goto Lstats;


Lr3:
	next;
	mes .npcName$;
	mes "It will cost you ^0000FF10 Mithril Coins^000000 to awaken this item.";
	next;
	mes .npcName$;
	mes "Alright, Let's see what I can do!";
	mes "By the way, you can only awaken it once unless you have a ^0000FFRe-Awakening Scroll^000000.";
	menu "Lets do it!",-;
	next;
	if(!getequipisequiped(EQI_SHOES)) goto Lnoeqp;
	if(countitem(674) < 10) goto Lnenough;
	set @refine,getequiprefinerycnt(EQI_SHOES);
	set @item,getequipid(EQI_SHOES);
	if(countitem(@item) > 1) goto Lmore1;
	set @card,getequipcardid(EQI_SHOES,0);
	set @card1,getequipcardid(EQI_SHOES,2);
	set @card2,getequipcardid(EQI_SHOES,3);

	if(getequipcardid(EQI_SHOES,3) > 0) {
		mes .npcName$;
		mes "This item has already been awakened, do you want to re-awaken it?";
		menu "Yes please.",-;
		next;
		if(countitem(29996) < 1) {
		mes .npcName$;
		mes "You need an awakening scroll in order to continue!";
		close;
		}
		delitem 29996,1;

	}
	goto Lstats;


Lstats:
	set @stat,rand(1,50); //Increase the 2nd value, if set above 60, it is recognized to be the chance to fail (ex. 100 would give it a 40% chance to fail, 60% chance to give random stats..

	set @c1,rand(1,3);
	set @c2,rand(1,3);
	set @c3,rand(1,3);
	switch(@stat){
		case 1: set @bonus,4700; break;
		case 2: set @bonus,4701; break;
		case 3: set @bonus,4702; break;

		case 4:
			switch(@c3){
				case 1: set @bonus,4700; break;
				case 2: set @bonus,4701; break;
				default: set @bonus,4702; break;
			}
			break;


		case 5: 
			switch(@c2){
				case 1: set @bonus,4700; break;
				case 2: set @bonus,4701; break;
				default: set @bonus,4702; break;
			}
			break;

		case 6: 
			switch(@c1){
				case 1: set @bonus,4700; break;
				case 2: set @bonus,4701; break;
				default: set @bonus,4702; break;
			}
			break;

		case 7: set @bonus,4710; break;
		case 8: set @bonus,4711; break;
		case 9: set @bonus,4712; break;

		case 10: 
			switch(@c3){
				case 1: set @bonus,4710; break;
				case 2: set @bonus,4711; break;
				default: set @bonus,4712; break;
			}
			break;

		case 11: 
			switch(@c2){
				case 1: set @bonus,4710; break;
				case 2: set @bonus,4711; break;
				default: set @bonus,4712; break;
			}
			break;

		case 12: 
			switch(@c1){
				case 1: set @bonus,4710; break;
				case 2: set @bonus,4711; break;
				default: set @bonus,4712; break;
			}
			break;

		case 13: set @bonus,4720; break;
		case 14: set @bonus,4721; break;
		case 15: set @bonus,4722; break;

		case 16: 
			switch(@c3){
				case 1: set @bonus,4720; break;
				case 2: set @bonus,4721; break;
				default: set @bonus,4722; break;
			}
			break;

		case 17: 
			switch(@c2){
				case 1: set @bonus,4720; break;
				case 2: set @bonus,4721; break;
				default: set @bonus,4722; break;
			}
			break;


		case 18: 
			switch(@c1){
				case 1: set @bonus,4720; break;
				case 2: set @bonus,4721; break;
				default: set @bonus,4722; break;
			}
			break;

		case 19: set @bonus,4730; break;
		case 20: set @bonus,4731; break;
		case 21: set @bonus,4732; break;

		case 22: 
			switch(@c3){
				case 1: set @bonus,4730; break;
				case 2: set @bonus,4731; break;
				default: set @bonus,4732; break;
			}
			break;

		case 23: 
			switch(@c2){
				case 1: set @bonus,4730; break;
				case 2: set @bonus,4731; break;
				default: set @bonus,4732; break;
			}
			break;

		case 24: 
			switch(@c1){
				case 1: set @bonus,4730; break;
				case 2: set @bonus,4731; break;
				default: set @bonus,4732; break;
			}
			break;

		case 25: set @bonus,4740; break;
		case 26: set @bonus,4741; break;
		case 27: set @bonus,4742; break;

		case 28: 
			switch(@c3){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4742; break;
			}
			break;

		case 29: 
			switch(@c2){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4742; break;
			}
			break;

		case 30: 
			switch(@c1){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4742; break;
			}
			break;

		case 31: set @bonus,4750; break;
		case 32: set @bonus,4751; break;
		case 33: set @bonus,4752; break;

		case 34: 
			switch(@c3){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4742; break;
			}
		break;

		case 35: 
			switch(@c2){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4758; break;
			}
			break;

		case 36: 
			switch(@c1){
				case 1: set @bonus,4740; break;
				case 2: set @bonus,4741; break;
				default: set @bonus,4759; break;
			}
		break;

		default: break;
	}
mes .npcName$;
//Uncomment the lines below if you want to enable the fail feature.
if(@stat > 35) {
	mes "Sorry, The awakening process failed.";
	misceffect 155;
	emotion e_omg;
}
else {
	mes "Congratulations! Your armor has been awakened!";
	delitem2 @item,1,1,@refine,0,@card,0,@card1,@card2;
	getitem2 @item,1,1,@refine,0,@card,0,@card1,@bonus;
	misceffect 154;
	emotion e_cash;
}
delitem 674,10;
close;

Lweap:
	mes .npcName$;
	mes "I can only awaken armors..";
	emotion e_swt;
	close;

Lnoeqp:
	mes .npcName$;
	mes "You're not wearing anything you dum dum!";
	emotion e_an;
	close;

Lmore1:
	mes .npcName$;
	mes "You must NOT have more than 1 of the same item you are wearing in your inventory in order for my appraisal to be successful.";
	emotion e_swt;
	close;

Lnenough:
	mes .npcName$;
	mes "Are you trying to trick me?";
	emotion e_an;
	close;

Lhelp:
	next;
	mes .npcName$;
	mes "I can awaken your armor for a price of ^0000FF10 Mithril Coins^000000";
	mes "It can give you amazing power from the 6 basic attributes, up to +10 as its bonus stat!";
	mes "(^EE0000Ex. STR+8^000000)";
	next;
	mes .npcName$;
//Uncomment if the fail feature is enabled..
//	mes "The awakening does not fail, but the stat bonus will always be random, I will still take your payment for the process..";
	mes "I can only awaken it once, but with the help of the ^0000FFRe-awakening Scroll^000000, I can reshuffle the bonus if you are not satisfied with the current bonus.";
	next;
	mes .npcName$;
	mes "Do you want to proceed?";
	menu "Lets go!",Lawake;
	close;

OnInit:
	set .npcName$,"[^0000FF Shaulu ^000000]";
	end;

}