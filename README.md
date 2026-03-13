package com.myclient;

import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.common.event.FMLInitializationEvent;

@Mod(modid = "myclient", name = "MyClient", version = "1.0")
public class MyClient {

    public static MyClient instance;

    @Mod.EventHandler
    public void init(FMLInitializationEvent event) {

        ModManager.init();

    }

}
package com.myclient.mod;

public class Mod {

    public String name;
    public boolean enabled;

    public Mod(String name){
        this.name = name;
    }

    public void toggle(){

        enabled = !enabled;

        if(enabled){
            onEnable();
        }else{
            onDisable();
        }

    }

    public void onEnable(){}
    public void onDisable(){}
    public void onUpdate(){}

}package com.myclient.mod;

import java.util.ArrayList;

public class ModManager {

    public static ArrayList<Mod> mods = new ArrayList<>();

    public static void init(){

        mods.add(new SprintMod());
        mods.add(new FullbrightMod());

    }

    public static void update(){

        for(Mod m : mods){

            if(m.enabled){
                m.onUpdate();
            }

        }

    }

}package com.myclient.mod;

import net.minecraft.client.Minecraft;

public class SprintMod extends Mod {

    Minecraft mc = Minecraft.getMinecraft();

    public SprintMod(){
        super("Sprint");
    }

    public void onUpdate(){

        if(mc.player != null){
            mc.player.setSprinting(true);
        }

    }

}package com.myclient.mod;

import net.minecraft.client.Minecraft;

public class FullbrightMod extends Mod {

    Minecraft mc = Minecraft.getMinecraft();

    public FullbrightMod(){
        super("Fullbright");
    }

    public void onEnable(){
        mc.gameSettings.gammaSetting = 100f;
    }

    public void onDisable(){
        mc.gameSettings.gammaSetting = 1f;
    }

}if(Keyboard.isKeyDown(Keyboard.KEY_RSHIFT)){
    Minecraft.getMinecraft().displayGuiScreen(new ClickGUI());
}package com.myclient.gui;

import net.minecraft.client.gui.GuiScreen;

public class ClickGUI extends GuiScreen {

    public void drawScreen(int mouseX,int mouseY,float partialTicks){

        drawDefaultBackground();

        drawString(fontRenderer,"MyClient ClickGUI",20,20,0xffffff);

        super.drawScreen(mouseX,mouseY,partialTicks);

    }

}src/main/java/com/myclient/

 MyClient.java
 mod/
   Mod.java
   ModManager.java
   SprintMod.java
   FullbrightMod.java
 gui/
   ClickGUI.java
