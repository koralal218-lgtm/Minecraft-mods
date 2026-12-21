import os, json, random, math
from PIL import Image

ROOT = os.path.join(os.path.dirname(os.path.abspath(__file__)), "funstuff")
M = "funstuff"
JAVA = f"{ROOT}/src/main/java/com/funstuff"
RES = f"{ROOT}/src/main/resources"
ASSETS = f"{RES}/assets/{M}"
DATA = f"{RES}/data/{M}"
MCDATA = f"{RES}/data/minecraft"


def W(path, text):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w", encoding="utf-8") as f:
        f.write(text)


def J(path, obj):
    W(path, json.dumps(obj, indent=2, ensure_ascii=False) + "\n")


# ------------------------------------------------------------------ build files
W(f"{ROOT}/settings.gradle", """pluginManagement {
    repositories {
        gradlePluginPortal()
        maven { url = 'https://maven.neoforged.net/releases' }
    }
}
rootProject.name = 'funstuff'
""")

W(f"{ROOT}/gradle.properties", """org.gradle.jvmargs=-Xmx2G
org.gradle.daemon=false
org.gradle.parallel=true
""")

W(f"{ROOT}/build.gradle", """plugins {
    id 'java-library'
    id 'idea'
    id 'net.neoforged.moddev' version '2.0.78'
}

version = '0.1.0'
group = 'com.funstuff'

base {
    archivesName = 'funstuff'
}

java.toolchain.languageVersion = JavaLanguageVersion.of(21)

neoForge {
    version = '21.1.172'

    mods {
        funstuff {
            sourceSet(sourceSets.main)
        }
    }
}

tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
}
""")

W(f"{ROOT}/.gitignore", """.gradle/
build/
run/
.idea/
*.iml
""")

W(f"{RES}/META-INF/neoforge.mods.toml", """modLoader = "javafml"
loaderVersion = "[1,)"
license = "MIT"

[[mods]]
modId = "funstuff"
version = "0.1.0"
displayName = "Fun Stuff"
description = '''Rubies, sapphires, new mobs, tools and armor.'''

[[dependencies.funstuff]]
modId = "neoforge"
type = "required"
versionRange = "[21.1,)"
ordering = "NONE"
side = "BOTH"

[[dependencies.funstuff]]
modId = "minecraft"
type = "required"
versionRange = "[1.21.1]"
ordering = "NONE"
side = "BOTH"
""")

# ------------------------------------------------------------------ java
W(f"{JAVA}/FunStuff.java", """package com.funstuff;

import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.common.Mod;

@Mod(FunStuff.MOD_ID)
public class FunStuff {
    public static final String MOD_ID = "funstuff";

    public FunStuff(IEventBus modBus) {
        ModBlocks.BLOCKS.register(modBus);
        ModItems.ITEMS.register(modBus);
        ModArmorMaterials.MATERIALS.register(modBus);
        ModEntities.ENTITIES.register(modBus);
        ModCreativeTabs.TABS.register(modBus);
    }
}
""")

W(f"{JAVA}/ModBlocks.java", """package com.funstuff;

import net.minecraft.util.valueproviders.UniformInt;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.DropExperienceBlock;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.neoforged.neoforge.registries.DeferredBlock;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ModBlocks {
    public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks(FunStuff.MOD_ID);

    public static final DeferredBlock<Block> RUBY_ORE = BLOCKS.register("ruby_ore",
            () -> new DropExperienceBlock(UniformInt.of(3, 7), BlockBehaviour.Properties.ofFullCopy(Blocks.DIAMOND_ORE)));
    public static final DeferredBlock<Block> DEEPSLATE_RUBY_ORE = BLOCKS.register("deepslate_ruby_ore",
            () -> new DropExperienceBlock(UniformInt.of(3, 7), BlockBehaviour.Properties.ofFullCopy(Blocks.DEEPSLATE_DIAMOND_ORE)));
    public static final DeferredBlock<Block> RUBY_BLOCK = BLOCKS.register("ruby_block",
            () -> new Block(BlockBehaviour.Properties.ofFullCopy(Blocks.DIAMOND_BLOCK)));

    public static final DeferredBlock<Block> SAPPHIRE_ORE = BLOCKS.register("sapphire_ore",
            () -> new DropExperienceBlock(UniformInt.of(3, 7), BlockBehaviour.Properties.ofFullCopy(Blocks.DIAMOND_ORE)));
    public static final DeferredBlock<Block> DEEPSLATE_SAPPHIRE_ORE = BLOCKS.register("deepslate_sapphire_ore",
            () -> new DropExperienceBlock(UniformInt.of(3, 7), BlockBehaviour.Properties.ofFullCopy(Blocks.DEEPSLATE_DIAMOND_ORE)));
    public static final DeferredBlock<Block> SAPPHIRE_BLOCK = BLOCKS.register("sapphire_block",
            () -> new Block(BlockBehaviour.Properties.ofFullCopy(Blocks.DIAMOND_BLOCK)));
}
""")

W(f"{JAVA}/ModArmorMaterials.java", """package com.funstuff;

import java.util.EnumMap;
import java.util.List;

import net.minecraft.Util;
import net.minecraft.core.Holder;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.item.ArmorItem;
import net.minecraft.world.item.ArmorMaterial;
import net.minecraft.world.item.crafting.Ingredient;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ModArmorMaterials {
    public static final DeferredRegister<ArmorMaterial> MATERIALS =
            DeferredRegister.create(Registries.ARMOR_MATERIAL, FunStuff.MOD_ID);

    public static final Holder<ArmorMaterial> RUBY = MATERIALS.register("ruby", () -> new ArmorMaterial(
            Util.make(new EnumMap<ArmorItem.Type, Integer>(ArmorItem.Type.class), map -> {
                map.put(ArmorItem.Type.BOOTS, 3);
                map.put(ArmorItem.Type.LEGGINGS, 6);
                map.put(ArmorItem.Type.CHESTPLATE, 8);
                map.put(ArmorItem.Type.HELMET, 3);
                map.put(ArmorItem.Type.BODY, 11);
            }),
            15,
            SoundEvents.ARMOR_EQUIP_DIAMOND,
            () -> Ingredient.of(ModItems.RUBY.get()),
            List.of(new ArmorMaterial.Layer(ResourceLocation.fromNamespaceAndPath(FunStuff.MOD_ID, "ruby"))),
            1.0F,
            0.0F));
}
""")

W(f"{JAVA}/ModItems.java", """package com.funstuff;

import java.util.function.Supplier;

import net.minecraft.tags.BlockTags;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.food.FoodProperties;
import net.minecraft.world.item.ArmorItem;
import net.minecraft.world.item.AxeItem;
import net.minecraft.world.item.DiggerItem;
import net.minecraft.world.item.HoeItem;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.PickaxeItem;
import net.minecraft.world.item.Rarity;
import net.minecraft.world.item.ShovelItem;
import net.minecraft.world.item.SwordItem;
import net.minecraft.world.item.Tier;
import net.minecraft.world.item.crafting.Ingredient;
import net.neoforged.neoforge.common.DeferredSpawnEgg;
import net.neoforged.neoforge.common.SimpleTier;
import net.neoforged.neoforge.registries.DeferredItem;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ModItems {
    public static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(FunStuff.MOD_ID);

    public static final Tier RUBY_TIER = new SimpleTier(BlockTags.INCORRECT_FOR_IRON_TOOL, 900, 7.0F, 2.5F, 14,
            () -> Ingredient.of(ModItems.RUBY.get()));

    // gems
    public static final DeferredItem<Item> RUBY = ITEMS.registerSimpleItem("ruby");
    public static final DeferredItem<Item> SAPPHIRE = ITEMS.registerSimpleItem("sapphire");

    // block items
    public static final Supplier<? extends Item> RUBY_ORE_ITEM = ITEMS.registerSimpleBlockItem("ruby_ore", ModBlocks.RUBY_ORE);
    public static final Supplier<? extends Item> DEEPSLATE_RUBY_ORE_ITEM = ITEMS.registerSimpleBlockItem("deepslate_ruby_ore", ModBlocks.DEEPSLATE_RUBY_ORE);
    public static final Supplier<? extends Item> RUBY_BLOCK_ITEM = ITEMS.registerSimpleBlockItem("ruby_block", ModBlocks.RUBY_BLOCK);
    public static final Supplier<? extends Item> SAPPHIRE_ORE_ITEM = ITEMS.registerSimpleBlockItem("sapphire_ore", ModBlocks.SAPPHIRE_ORE);
    public static final Supplier<? extends Item> DEEPSLATE_SAPPHIRE_ORE_ITEM = ITEMS.registerSimpleBlockItem("deepslate_sapphire_ore", ModBlocks.DEEPSLATE_SAPPHIRE_ORE);
    public static final Supplier<? extends Item> SAPPHIRE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem("sapphire_block", ModBlocks.SAPPHIRE_BLOCK);

    // tools
    public static final DeferredItem<SwordItem> RUBY_SWORD = ITEMS.registerItem("ruby_sword",
            p -> new SwordItem(RUBY_TIER, p.attributes(SwordItem.createAttributes(RUBY_TIER, 3, -2.4F))));
    public static final DeferredItem<PickaxeItem> RUBY_PICKAXE = ITEMS.registerItem("ruby_pickaxe",
            p -> new PickaxeItem(RUBY_TIER, p.attributes(PickaxeItem.createAttributes(RUBY_TIER, 1.0F, -2.8F))));
    public static final DeferredItem<AxeItem> RUBY_AXE = ITEMS.registerItem("ruby_axe",
            p -> new AxeItem(RUBY_TIER, p.attributes(AxeItem.createAttributes(RUBY_TIER, 6.0F, -3.1F))));
    public static final DeferredItem<ShovelItem> RUBY_SHOVEL = ITEMS.registerItem("ruby_shovel",
            p -> new ShovelItem(RUBY_TIER, p.attributes(ShovelItem.createAttributes(RUBY_TIER, 1.5F, -3.0F))));
    public static final DeferredItem<HoeItem> RUBY_HOE = ITEMS.registerItem("ruby_hoe",
            p -> new HoeItem(RUBY_TIER, p.attributes(HoeItem.createAttributes(RUBY_TIER, -2.0F, -1.0F))));

    // armor
    public static final DeferredItem<ArmorItem> RUBY_HELMET = ITEMS.registerItem("ruby_helmet",
            p -> new ArmorItem(ModArmorMaterials.RUBY, ArmorItem.Type.HELMET, p.durability(ArmorItem.Type.HELMET.getDurability(33))));
    public static final DeferredItem<ArmorItem> RUBY_CHESTPLATE = ITEMS.registerItem("ruby_chestplate",
            p -> new ArmorItem(ModArmorMaterials.RUBY, ArmorItem.Type.CHESTPLATE, p.durability(ArmorItem.Type.CHESTPLATE.getDurability(33))));
    public static final DeferredItem<ArmorItem> RUBY_LEGGINGS = ITEMS.registerItem("ruby_leggings",
            p -> new ArmorItem(ModArmorMaterials.RUBY, ArmorItem.Type.LEGGINGS, p.durability(ArmorItem.Type.LEGGINGS.getDurability(33))));
    public static final DeferredItem<ArmorItem> RUBY_BOOTS = ITEMS.registerItem("ruby_boots",
            p -> new ArmorItem(ModArmorMaterials.RUBY, ArmorItem.Type.BOOTS, p.durability(ArmorItem.Type.BOOTS.getDurability(33))));

    // fun items
    public static final DeferredItem<Item> RUBY_APPLE = ITEMS.registerItem("ruby_apple",
            p -> new Item(p.rarity(Rarity.RARE).food(new FoodProperties.Builder()
                    .nutrition(6)
                    .saturationModifier(1.2F)
                    .alwaysEdible()
                    .effect(() -> new MobEffectInstance(MobEffects.REGENERATION, 200, 1), 1.0F)
                    .effect(() -> new MobEffectInstance(MobEffects.ABSORPTION, 2400, 1), 1.0F)
                    .build())));
    public static final DeferredItem<SapphireWand> SAPPHIRE_WAND = ITEMS.registerItem("sapphire_wand",
            p -> new SapphireWand(p.durability(64).rarity(Rarity.UNCOMMON)));

    // spawn eggs
    public static final Supplier<? extends Item> RUBY_ZOMBIE_SPAWN_EGG = ITEMS.register("ruby_zombie_spawn_egg",
            () -> new DeferredSpawnEgg(ModEntities.RUBY_ZOMBIE, 0xC81E32, 0x3A0A10, new Item.Properties()));
    public static final Supplier<? extends Item> GEM_PIG_SPAWN_EGG = ITEMS.register("gem_pig_spawn_egg",
            () -> new DeferredSpawnEgg(ModEntities.GEM_PIG, 0xF0A0B0, 0xC81E32, new Item.Properties()));
    public static final Supplier<? extends Item> CRYSTAL_SPIDER_SPAWN_EGG = ITEMS.register("crystal_spider_spawn_egg",
            () -> new DeferredSpawnEgg(ModEntities.CRYSTAL_SPIDER, 0x2850E6, 0x82B4FF, new Item.Properties()));
}
""")

W(f"{JAVA}/SapphireWand.java", """package com.funstuff;

import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundSource;
import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResultHolder;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.Level;

/** Right click: speed + jump boost + a little glow for 20 seconds. */
public class SapphireWand extends Item {
    public SapphireWand(Properties properties) {
        super(properties);
    }

    @Override
    public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
        ItemStack stack = player.getItemInHand(hand);
        if (!level.isClientSide) {
            player.addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SPEED, 400, 2));
            player.addEffect(new MobEffectInstance(MobEffects.JUMP, 400, 2));
            player.addEffect(new MobEffectInstance(MobEffects.GLOWING, 400, 0));
            level.playSound(null, player.blockPosition(), SoundEvents.AMETHYST_BLOCK_CHIME, SoundSource.PLAYERS, 1.0F, 1.0F);
            stack.hurtAndBreak(1, player, LivingEntity.getSlotForHand(hand));
        }
        player.getCooldowns().addCooldown(this, 100);
        return InteractionResultHolder.sidedSuccess(stack, level.isClientSide());
    }
}
""")

W(f"{JAVA}/ModCreativeTabs.java", """package com.funstuff;

import java.util.function.Supplier;

import net.minecraft.core.registries.Registries;
import net.minecraft.network.chat.Component;
import net.minecraft.world.item.CreativeModeTab;
import net.minecraft.world.item.ItemStack;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ModCreativeTabs {
    public static final DeferredRegister<CreativeModeTab> TABS =
            DeferredRegister.create(Registries.CREATIVE_MODE_TAB, FunStuff.MOD_ID);

    public static final Supplier<CreativeModeTab> MAIN = TABS.register("main", () -> CreativeModeTab.builder()
            .title(Component.translatable("itemGroup.funstuff"))
            .icon(() -> new ItemStack(ModItems.RUBY.get()))
            .displayItems((params, output) -> ModItems.ITEMS.getEntries().forEach(e -> output.accept(e.get())))
            .build());
}
""")

W(f"{JAVA}/ModEntities.java", """package com.funstuff;

import net.minecraft.core.registries.Registries;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.MobCategory;
import net.neoforged.neoforge.registries.DeferredHolder;
import net.neoforged.neoforge.registries.DeferredRegister;

public class ModEntities {
    public static final DeferredRegister<EntityType<?>> ENTITIES =
            DeferredRegister.create(Registries.ENTITY_TYPE, FunStuff.MOD_ID);

    public static final DeferredHolder<EntityType<?>, EntityType<RubyZombie>> RUBY_ZOMBIE = ENTITIES.register("ruby_zombie",
            () -> EntityType.Builder.of(RubyZombie::new, MobCategory.MONSTER)
                    .sized(0.6F, 1.95F).clientTrackingRange(8).build("ruby_zombie"));

    public static final DeferredHolder<EntityType<?>, EntityType<GemPig>> GEM_PIG = ENTITIES.register("gem_pig",
            () -> EntityType.Builder.of(GemPig::new, MobCategory.CREATURE)
                    .sized(0.9F, 0.9F).clientTrackingRange(10).build("gem_pig"));

    public static final DeferredHolder<EntityType<?>, EntityType<CrystalSpider>> CRYSTAL_SPIDER = ENTITIES.register("crystal_spider",
            () -> EntityType.Builder.of(CrystalSpider::new, MobCategory.MONSTER)
                    .sized(1.4F, 0.9F).clientTrackingRange(8).build("crystal_spider"));
}
""")

W(f"{JAVA}/RubyZombie.java", """package com.funstuff;

import net.minecraft.core.BlockPos;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.ai.attributes.AttributeSupplier;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.ai.goal.FloatGoal;
import net.minecraft.world.entity.ai.goal.LookAtPlayerGoal;
import net.minecraft.world.entity.ai.goal.MeleeAttackGoal;
import net.minecraft.world.entity.ai.goal.RandomLookAroundGoal;
import net.minecraft.world.entity.ai.goal.WaterAvoidingRandomStrollGoal;
import net.minecraft.world.entity.ai.goal.target.HurtByTargetGoal;
import net.minecraft.world.entity.ai.goal.target.NearestAttackableTargetGoal;
import net.minecraft.world.entity.monster.Monster;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.state.BlockState;

/** A tough ruby zombie. Does not burn in the sun and weakens whoever it hits. */
public class RubyZombie extends Monster {
    public RubyZombie(EntityType<? extends Monster> type, Level level) {
        super(type, level);
    }

    @Override
    protected void registerGoals() {
        this.goalSelector.addGoal(0, new FloatGoal(this));
        this.goalSelector.addGoal(2, new MeleeAttackGoal(this, 1.1D, false));
        this.goalSelector.addGoal(5, new WaterAvoidingRandomStrollGoal(this, 1.0D));
        this.goalSelector.addGoal(6, new LookAtPlayerGoal(this, Player.class, 8.0F));
        this.goalSelector.addGoal(7, new RandomLookAroundGoal(this));
        this.targetSelector.addGoal(1, new HurtByTargetGoal(this));
        this.targetSelector.addGoal(2, new NearestAttackableTargetGoal<>(this, Player.class, true));
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Monster.createMonsterAttributes()
                .add(Attributes.MAX_HEALTH, 30.0D)
                .add(Attributes.MOVEMENT_SPEED, 0.25D)
                .add(Attributes.ATTACK_DAMAGE, 5.0D)
                .add(Attributes.ARMOR, 6.0D)
                .add(Attributes.FOLLOW_RANGE, 32.0D);
    }

    @Override
    public boolean doHurtTarget(Entity target) {
        if (super.doHurtTarget(target)) {
            if (target instanceof LivingEntity living) {
                living.addEffect(new MobEffectInstance(MobEffects.WEAKNESS, 100, 0));
            }
            return true;
        }
        return false;
    }

    @Override
    protected SoundEvent getAmbientSound() {
        return SoundEvents.ZOMBIE_AMBIENT;
    }

    @Override
    protected SoundEvent getHurtSound(DamageSource source) {
        return SoundEvents.ZOMBIE_HURT;
    }

    @Override
    protected SoundEvent getDeathSound() {
        return SoundEvents.ZOMBIE_DEATH;
    }

    @Override
    protected void playStepSound(BlockPos pos, BlockState state) {
        this.playSound(SoundEvents.ZOMBIE_STEP, 0.15F, 1.0F);
    }
}
""")

W(f"{JAVA}/GemPig.java", """package com.funstuff;

import net.minecraft.core.BlockPos;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.entity.AgeableMob;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.ai.attributes.AttributeSupplier;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.ai.goal.BreedGoal;
import net.minecraft.world.entity.ai.goal.FloatGoal;
import net.minecraft.world.entity.ai.goal.FollowParentGoal;
import net.minecraft.world.entity.ai.goal.LookAtPlayerGoal;
import net.minecraft.world.entity.ai.goal.PanicGoal;
import net.minecraft.world.entity.ai.goal.RandomLookAroundGoal;
import net.minecraft.world.entity.ai.goal.TemptGoal;
import net.minecraft.world.entity.ai.goal.WaterAvoidingRandomStrollGoal;
import net.minecraft.world.entity.animal.Animal;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.crafting.Ingredient;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.state.BlockState;

/** A friendly pig that occasionally lays a ruby. Breed it with carrots. */
public class GemPig extends Animal {
    private int rubyTimer;

    public GemPig(EntityType<? extends Animal> type, Level level) {
        super(type, level);
        this.rubyTimer = 6000 + this.random.nextInt(6000);
    }

    @Override
    protected void registerGoals() {
        this.goalSelector.addGoal(0, new FloatGoal(this));
        this.goalSelector.addGoal(1, new PanicGoal(this, 1.5D));
        this.goalSelector.addGoal(2, new BreedGoal(this, 1.0D));
        this.goalSelector.addGoal(3, new TemptGoal(this, 1.2D, Ingredient.of(Items.CARROT), false));
        this.goalSelector.addGoal(4, new FollowParentGoal(this, 1.1D));
        this.goalSelector.addGoal(5, new WaterAvoidingRandomStrollGoal(this, 1.0D));
        this.goalSelector.addGoal(6, new LookAtPlayerGoal(this, Player.class, 6.0F));
        this.goalSelector.addGoal(7, new RandomLookAroundGoal(this));
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Animal.createMobAttributes()
                .add(Attributes.MAX_HEALTH, 14.0D)
                .add(Attributes.MOVEMENT_SPEED, 0.25D);
    }

    @Override
    public void aiStep() {
        super.aiStep();
        if (!this.level().isClientSide && this.isAlive() && !this.isBaby()) {
            if (--this.rubyTimer <= 0) {
                this.spawnAtLocation(ModItems.RUBY.get());
                this.playSound(SoundEvents.AMETHYST_BLOCK_CHIME, 1.0F, 1.0F);
                this.rubyTimer = 6000 + this.random.nextInt(6000);
            }
        }
    }

    @Override
    public boolean isFood(ItemStack stack) {
        return stack.is(Items.CARROT);
    }

    @Override
    public AgeableMob getBreedOffspring(ServerLevel level, AgeableMob otherParent) {
        return ModEntities.GEM_PIG.get().create(level);
    }

    @Override
    protected SoundEvent getAmbientSound() {
        return SoundEvents.PIG_AMBIENT;
    }

    @Override
    protected SoundEvent getHurtSound(DamageSource source) {
        return SoundEvents.PIG_HURT;
    }

    @Override
    protected SoundEvent getDeathSound() {
        return SoundEvents.PIG_DEATH;
    }

    @Override
    protected void playStepSound(BlockPos pos, BlockState state) {
        this.playSound(SoundEvents.PIG_STEP, 0.15F, 1.0F);
    }
}
""")

W(f"{JAVA}/CrystalSpider.java", """package com.funstuff;

import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.ai.attributes.AttributeSupplier;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.monster.Spider;
import net.minecraft.world.level.Level;

/** A sapphire-blue spider with a poisonous bite. */
public class CrystalSpider extends Spider {
    public CrystalSpider(EntityType<? extends Spider> type, Level level) {
        super(type, level);
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Spider.createAttributes()
                .add(Attributes.MAX_HEALTH, 26.0D)
                .add(Attributes.ATTACK_DAMAGE, 3.0D);
    }

    @Override
    public boolean doHurtTarget(Entity target) {
        if (super.doHurtTarget(target)) {
            if (target instanceof LivingEntity living) {
                living.addEffect(new MobEffectInstance(MobEffects.POISON, 100, 0));
            }
            return true;
        }
        return false;
    }
}
""")

W(f"{JAVA}/ModEvents.java", """package com.funstuff;

import net.minecraft.world.entity.SpawnPlacementTypes;
import net.minecraft.world.entity.animal.Animal;
import net.minecraft.world.entity.monster.Monster;
import net.minecraft.world.level.levelgen.Heightmap;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.event.entity.EntityAttributeCreationEvent;
import net.neoforged.neoforge.event.entity.RegisterSpawnPlacementsEvent;

@EventBusSubscriber(modid = FunStuff.MOD_ID, bus = EventBusSubscriber.Bus.MOD)
public class ModEvents {
    @SubscribeEvent
    public static void attributes(EntityAttributeCreationEvent event) {
        event.put(ModEntities.RUBY_ZOMBIE.get(), RubyZombie.createAttributes().build());
        event.put(ModEntities.GEM_PIG.get(), GemPig.createAttributes().build());
        event.put(ModEntities.CRYSTAL_SPIDER.get(), CrystalSpider.createAttributes().build());
    }

    @SubscribeEvent
    public static void spawnPlacements(RegisterSpawnPlacementsEvent event) {
        event.register(ModEntities.RUBY_ZOMBIE.get(), SpawnPlacementTypes.ON_GROUND,
                Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, Monster::checkMonsterSpawnRules,
                RegisterSpawnPlacementsEvent.Operation.REPLACE);
        event.register(ModEntities.CRYSTAL_SPIDER.get(), SpawnPlacementTypes.ON_GROUND,
                Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, Monster::checkMonsterSpawnRules,
                RegisterSpawnPlacementsEvent.Operation.REPLACE);
        event.register(ModEntities.GEM_PIG.get(), SpawnPlacementTypes.ON_GROUND,
                Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, Animal::checkAnimalSpawnRules,
                RegisterSpawnPlacementsEvent.Operation.REPLACE);
    }
}
""")

W(f"{JAVA}/client/ClientEvents.java", """package com.funstuff.client;

import com.funstuff.FunStuff;
import com.funstuff.ModEntities;

import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.EntityRenderersEvent;

@EventBusSubscriber(modid = FunStuff.MOD_ID, bus = EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
public class ClientEvents {
    @SubscribeEvent
    public static void renderers(EntityRenderersEvent.RegisterRenderers event) {
        event.registerEntityRenderer(ModEntities.RUBY_ZOMBIE.get(), RubyZombieRenderer::new);
        event.registerEntityRenderer(ModEntities.GEM_PIG.get(), GemPigRenderer::new);
        event.registerEntityRenderer(ModEntities.CRYSTAL_SPIDER.get(), CrystalSpiderRenderer::new);
    }
}
""")

W(f"{JAVA}/client/RubyZombieRenderer.java", """package com.funstuff.client;

import com.funstuff.FunStuff;
import com.funstuff.RubyZombie;

import net.minecraft.client.model.HumanoidModel;
import net.minecraft.client.model.geom.ModelLayers;
import net.minecraft.client.renderer.entity.EntityRendererProvider;
import net.minecraft.client.renderer.entity.HumanoidMobRenderer;
import net.minecraft.resources.ResourceLocation;

public class RubyZombieRenderer extends HumanoidMobRenderer<RubyZombie, HumanoidModel<RubyZombie>> {
    private static final ResourceLocation TEXTURE =
            ResourceLocation.fromNamespaceAndPath(FunStuff.MOD_ID, "textures/entity/ruby_zombie.png");

    public RubyZombieRenderer(EntityRendererProvider.Context context) {
        super(context, new HumanoidModel<>(context.bakeLayer(ModelLayers.ZOMBIE)), 0.5F);
    }

    @Override
    public ResourceLocation getTextureLocation(RubyZombie entity) {
        return TEXTURE;
    }
}
""")

W(f"{JAVA}/client/GemPigRenderer.java", """package com.funstuff.client;

import com.funstuff.FunStuff;
import com.funstuff.GemPig;

import net.minecraft.client.model.PigModel;
import net.minecraft.client.model.geom.ModelLayers;
import net.minecraft.client.renderer.entity.EntityRendererProvider;
import net.minecraft.client.renderer.entity.MobRenderer;
import net.minecraft.resources.ResourceLocation;

public class GemPigRenderer extends MobRenderer<GemPig, PigModel<GemPig>> {
    private static final ResourceLocation TEXTURE =
            ResourceLocation.fromNamespaceAndPath(FunStuff.MOD_ID, "textures/entity/gem_pig.png");

    public GemPigRenderer(EntityRendererProvider.Context context) {
        super(context, new PigModel<>(context.bakeLayer(ModelLayers.PIG)), 0.7F);
    }

    @Override
    public ResourceLocation getTextureLocation(GemPig entity) {
        return TEXTURE;
    }
}
""")

W(f"{JAVA}/client/CrystalSpiderRenderer.java", """package com.funstuff.client;

import com.funstuff.CrystalSpider;
import com.funstuff.FunStuff;

import net.minecraft.client.model.SpiderModel;
import net.minecraft.client.model.geom.ModelLayers;
import net.minecraft.client.renderer.entity.EntityRendererProvider;
import net.minecraft.client.renderer.entity.MobRenderer;
import net.minecraft.resources.ResourceLocation;

public class CrystalSpiderRenderer extends MobRenderer<CrystalSpider, SpiderModel<CrystalSpider>> {
    private static final ResourceLocation TEXTURE =
            ResourceLocation.fromNamespaceAndPath(FunStuff.MOD_ID, "textures/entity/crystal_spider.png");

    public CrystalSpiderRenderer(EntityRendererProvider.Context context) {
        super(context, new SpiderModel<>(context.bakeLayer(ModelLayers.SPIDER)), 0.8F);
    }

    @Override
    protected float getFlipDegrees(CrystalSpider spider) {
        return 180.0F;
    }

    @Override
    public ResourceLocation getTextureLocation(CrystalSpider entity) {
        return TEXTURE;
    }
}
""")

# ------------------------------------------------------------------ data / json
BLOCKS = ["ruby_ore", "deepslate_ruby_ore", "ruby_block",
          "sapphire_ore", "deepslate_sapphire_ore", "sapphire_block"]

# blockstates, block models, item models
for b in BLOCKS:
    J(f"{ASSETS}/blockstates/{b}.json", {"variants": {"": {"model": f"{M}:block/{b}"}}})
    J(f"{ASSETS}/models/block/{b}.json", {"parent": "minecraft:block/cube_all", "textures": {"all": f"{M}:block/{b}"}})
    J(f"{ASSETS}/models/item/{b}.json", {"parent": f"{M}:block/{b}"})

for i in ["ruby", "sapphire", "ruby_apple", "sapphire_wand",
          "ruby_helmet", "ruby_chestplate", "ruby_leggings", "ruby_boots"]:
    J(f"{ASSETS}/models/item/{i}.json", {"parent": "minecraft:item/generated", "textures": {"layer0": f"{M}:item/{i}"}})
for i in ["ruby_sword", "ruby_pickaxe", "ruby_axe", "ruby_shovel", "ruby_hoe"]:
    J(f"{ASSETS}/models/item/{i}.json", {"parent": "minecraft:item/handheld", "textures": {"layer0": f"{M}:item/{i}"}})
for e in ["ruby_zombie", "gem_pig", "crystal_spider"]:
    J(f"{ASSETS}/models/item/{e}_spawn_egg.json", {"parent": "minecraft:item/template_spawn_egg"})

# language
en = {
    "itemGroup.funstuff": "Fun Stuff",
    "block.funstuff.ruby_ore": "Ruby Ore",
    "block.funstuff.deepslate_ruby_ore": "Deepslate Ruby Ore",
    "block.funstuff.ruby_block": "Block of Ruby",
    "block.funstuff.sapphire_ore": "Sapphire Ore",
    "block.funstuff.deepslate_sapphire_ore": "Deepslate Sapphire Ore",
    "block.funstuff.sapphire_block": "Block of Sapphire",
    "item.funstuff.ruby": "Ruby",
    "item.funstuff.sapphire": "Sapphire",
    "item.funstuff.ruby_apple": "Ruby Apple",
    "item.funstuff.sapphire_wand": "Sapphire Wand",
    "item.funstuff.ruby_sword": "Ruby Sword",
    "item.funstuff.ruby_pickaxe": "Ruby Pickaxe",
    "item.funstuff.ruby_axe": "Ruby Axe",
    "item.funstuff.ruby_shovel": "Ruby Shovel",
    "item.funstuff.ruby_hoe": "Ruby Hoe",
    "item.funstuff.ruby_helmet": "Ruby Helmet",
    "item.funstuff.ruby_chestplate": "Ruby Chestplate",
    "item.funstuff.ruby_leggings": "Ruby Leggings",
    "item.funstuff.ruby_boots": "Ruby Boots",
    "item.funstuff.ruby_zombie_spawn_egg": "Ruby Zombie Spawn Egg",
    "item.funstuff.gem_pig_spawn_egg": "Gem Pig Spawn Egg",
    "item.funstuff.crystal_spider_spawn_egg": "Crystal Spider Spawn Egg",
    "entity.funstuff.ruby_zombie": "Ruby Zombie",
    "entity.funstuff.gem_pig": "Gem Pig",
    "entity.funstuff.crystal_spider": "Crystal Spider",
}
ru = {
    "itemGroup.funstuff": "Приколюхи",
    "block.funstuff.ruby_ore": "Рубиновая руда",
    "block.funstuff.deepslate_ruby_ore": "Глубинная рубиновая руда",
    "block.funstuff.ruby_block": "Рубиновый блок",
    "block.funstuff.sapphire_ore": "Сапфировая руда",
    "block.funstuff.deepslate_sapphire_ore": "Глубинная сапфировая руда",
    "block.funstuff.sapphire_block": "Сапфировый блок",
    "item.funstuff.ruby": "Рубин",
    "item.funstuff.sapphire": "Сапфир",
    "item.funstuff.ruby_apple": "Рубиновое яблоко",
    "item.funstuff.sapphire_wand": "Сапфировая палочка",
    "item.funstuff.ruby_sword": "Рубиновый меч",
    "item.funstuff.ruby_pickaxe": "Рубиновая кирка",
    "item.funstuff.ruby_axe": "Рубиновый топор",
    "item.funstuff.ruby_shovel": "Рубиновая лопата",
    "item.funstuff.ruby_hoe": "Рубиновая мотыга",
    "item.funstuff.ruby_helmet": "Рубиновый шлем",
    "item.funstuff.ruby_chestplate": "Рубиновый нагрудник",
    "item.funstuff.ruby_leggings": "Рубиновые поножи",
    "item.funstuff.ruby_boots": "Рубиновые ботинки",
    "item.funstuff.ruby_zombie_spawn_egg": "Яйцо призыва рубинового зомби",
    "item.funstuff.gem_pig_spawn_egg": "Яйцо призыва самоцветной свиньи",
    "item.funstuff.crystal_spider_spawn_egg": "Яйцо призыва кристального паука",
    "entity.funstuff.ruby_zombie": "Рубиновый зомби",
    "entity.funstuff.gem_pig": "Самоцветная свинья",
    "entity.funstuff.crystal_spider": "Кристальный паук",
}
J(f"{ASSETS}/lang/en_us.json", en)
J(f"{ASSETS}/lang/ru_ru.json", ru)

# loot tables: blocks
def self_drop(name):
    return {"type": "minecraft:block", "pools": [{"rolls": 1.0, "bonus_rolls": 0.0,
            "conditions": [{"condition": "minecraft:survives_explosion"}],
            "entries": [{"type": "minecraft:item", "name": f"{M}:{name}"}]}],
            "random_sequence": f"{M}:blocks/{name}"}

def ore_drop(name, gem):
    return {"type": "minecraft:block", "pools": [{"rolls": 1.0, "bonus_rolls": 0.0, "entries": [
        {"type": "minecraft:alternatives", "children": [
            {"type": "minecraft:item", "name": f"{M}:{name}",
             "conditions": [{"condition": "minecraft:match_tool", "predicate": {"predicates": {
                 "minecraft:enchantments": [{"enchantments": "minecraft:silk_touch", "levels": {"min": 1}}]}}}]},
            {"type": "minecraft:item", "name": f"{M}:{gem}", "functions": [
                {"function": "minecraft:apply_bonus", "enchantment": "minecraft:fortune", "formula": "minecraft:ore_drops"},
                {"function": "minecraft:explosion_decay"}]}]}]}],
        "random_sequence": f"{M}:blocks/{name}"}

for n in ["ruby_block", "sapphire_block"]:
    J(f"{DATA}/loot_table/blocks/{n}.json", self_drop(n))
for n in ["ruby_ore", "deepslate_ruby_ore"]:
    J(f"{DATA}/loot_table/blocks/{n}.json", ore_drop(n, "ruby"))
for n in ["sapphire_ore", "deepslate_sapphire_ore"]:
    J(f"{DATA}/loot_table/blocks/{n}.json", ore_drop(n, "sapphire"))

# loot tables: entities
def count_pool(item, lo, hi, looting=True):
    funcs = [{"function": "minecraft:set_count", "count": {"type": "minecraft:uniform", "min": float(lo), "max": float(hi)}}]
    if looting:
        funcs.append({"function": "minecraft:looting_enchant", "count": {"type": "minecraft:uniform", "min": 0.0, "max": 1.0}})
    return {"rolls": 1.0, "bonus_rolls": 0.0, "entries": [{"type": "minecraft:item", "name": item, "functions": funcs}]}

J(f"{DATA}/loot_table/entities/ruby_zombie.json", {"type": "minecraft:entity", "pools": [
    count_pool(f"{M}:ruby", 0, 2), count_pool("minecraft:rotten_flesh", 0, 2)]})
J(f"{DATA}/loot_table/entities/gem_pig.json", {"type": "minecraft:entity", "pools": [
    count_pool("minecraft:porkchop", 1, 3), count_pool(f"{M}:ruby", 0, 1)]})
J(f"{DATA}/loot_table/entities/crystal_spider.json", {"type": "minecraft:entity", "pools": [
    count_pool("minecraft:string", 0, 2), count_pool(f"{M}:sapphire", 0, 2)]})

# tags
J(f"{MCDATA}/tags/block/mineable/pickaxe.json", {"replace": False, "values": [f"{M}:{b}" for b in BLOCKS]})
J(f"{MCDATA}/tags/block/needs_iron_tool.json", {"replace": False, "values": [
    f"{M}:ruby_ore", f"{M}:deepslate_ruby_ore", f"{M}:sapphire_ore", f"{M}:deepslate_sapphire_ore"]})
J(f"{MCDATA}/tags/item/swords.json", {"replace": False, "values": [f"{M}:ruby_sword"]})
J(f"{MCDATA}/tags/item/pickaxes.json", {"replace": False, "values": [f"{M}:ruby_pickaxe"]})
J(f"{MCDATA}/tags/item/axes.json", {"replace": False, "values": [f"{M}:ruby_axe"]})
J(f"{MCDATA}/tags/item/shovels.json", {"replace": False, "values": [f"{M}:ruby_shovel"]})
J(f"{MCDATA}/tags/item/hoes.json", {"replace": False, "values": [f"{M}:ruby_hoe"]})

# recipes
def shaped(name, pattern, key, result, count=1, cat="misc"):
    J(f"{DATA}/recipe/{name}.json", {"type": "minecraft:crafting_shaped", "category": cat,
        "key": {k: {"item": v} for k, v in key.items()}, "pattern": pattern,
        "result": {"id": f"{M}:{result}", "count": count}})

for gem in ["ruby", "sapphire"]:
    shaped(f"{gem}_block", ["###", "###", "###"], {"#": f"{M}:{gem}"}, f"{gem}_block", cat="building")
    J(f"{DATA}/recipe/{gem}_from_{gem}_block.json", {"type": "minecraft:crafting_shapeless", "category": "misc",
        "ingredients": [{"item": f"{M}:{gem}_block"}], "result": {"id": f"{M}:{gem}", "count": 9}})
    for ore in [f"{gem}_ore", f"deepslate_{gem}_ore"]:
        for kind, t in [("smelting", 200), ("blasting", 100)]:
            J(f"{DATA}/recipe/{gem}_from_{kind}_{ore}.json", {"type": f"minecraft:{kind}", "category": "misc",
                "ingredient": {"item": f"{M}:{ore}"}, "result": {"id": f"{M}:{gem}"},
                "experience": 1.0, "cookingtime": t})

R = f"{M}:ruby"
S = "minecraft:stick"
shaped("ruby_sword", ["#", "#", "/"], {"#": R, "/": S}, "ruby_sword", cat="equipment")
shaped("ruby_pickaxe", ["###", " / ", " / "], {"#": R, "/": S}, "ruby_pickaxe", cat="equipment")
shaped("ruby_axe", ["##", "#/", " /"], {"#": R, "/": S}, "ruby_axe", cat="equipment")
shaped("ruby_shovel", ["#", "/", "/"], {"#": R, "/": S}, "ruby_shovel", cat="equipment")
shaped("ruby_hoe", ["##", " /", " /"], {"#": R, "/": S}, "ruby_hoe", cat="equipment")
shaped("ruby_helmet", ["###", "# #"], {"#": R}, "ruby_helmet", cat="equipment")
shaped("ruby_chestplate", ["# #", "###", "###"], {"#": R}, "ruby_chestplate", cat="equipment")
shaped("ruby_leggings", ["###", "# #", "# #"], {"#": R}, "ruby_leggings", cat="equipment")
shaped("ruby_boots", ["# #", "# #"], {"#": R}, "ruby_boots", cat="equipment")
shaped("ruby_apple", ["###", "#A#", "###"], {"#": R, "A": "minecraft:apple"}, "ruby_apple", cat="misc")
shaped("sapphire_wand", ["  #", " / ", "/  "], {"#": f"{M}:sapphire", "/": S}, "sapphire_wand", cat="equipment")

# worldgen
def ore_feature(name, size):
    gem = name
    J(f"{DATA}/worldgen/configured_feature/{gem}_ore.json", {"type": "minecraft:ore", "config": {
        "discard_chance_on_air_exposure": 0.0, "size": size, "targets": [
            {"state": {"Name": f"{M}:{gem}_ore"},
             "target": {"predicate_type": "minecraft:tag_match", "tag": "minecraft:stone_ore_replaceables"}},
            {"state": {"Name": f"{M}:deepslate_{gem}_ore"},
             "target": {"predicate_type": "minecraft:tag_match", "tag": "minecraft:deepslate_ore_replaceables"}}]}})

def placed(name, count, lo, hi):
    J(f"{DATA}/worldgen/placed_feature/{name}_ore.json", {"feature": f"{M}:{name}_ore", "placement": [
        {"type": "minecraft:count", "count": count},
        {"type": "minecraft:in_square"},
        {"type": "minecraft:height_range", "height": {"type": "minecraft:trapezoid",
            "min_inclusive": {"absolute": lo}, "max_inclusive": {"absolute": hi}}},
        {"type": "minecraft:biome"}]})

ore_feature("ruby", 7)
placed("ruby", 6, -64, 32)
ore_feature("sapphire", 5)
placed("sapphire", 4, -64, 0)

for n in ["ruby", "sapphire"]:
    J(f"{DATA}/neoforge/biome_modifier/add_{n}_ore.json", {
        "type": "neoforge:add_features", "biomes": "#minecraft:is_overworld",
        "features": f"{M}:{n}_ore", "step": "underground_ores"})

def spawn(name, biomes, weight, lo, hi):
    J(f"{DATA}/neoforge/biome_modifier/spawn_{name}.json", {
        "type": "neoforge:add_spawns", "biomes": biomes,
        "spawners": {"type": f"{M}:{name}", "weight": weight, "minCount": lo, "maxCount": hi}})

spawn("ruby_zombie", "#minecraft:is_overworld", 25, 1, 3)
spawn("crystal_spider", "#minecraft:is_overworld", 15, 1, 2)
spawn("gem_pig", "#minecraft:is_forest", 10, 2, 4)

# ------------------------------------------------------------------ textures
random.seed(1337)
TEX = f"{ASSETS}/textures"
os.makedirs(f"{TEX}/block", exist_ok=True)
os.makedirs(f"{TEX}/item", exist_ok=True)
os.makedirs(f"{TEX}/entity", exist_ok=True)
os.makedirs(f"{TEX}/models/armor", exist_ok=True)

GEMS = {
    "ruby": {"l": (255, 120, 130), "m": (222, 32, 54), "d": (135, 10, 32)},
    "sapphire": {"l": (140, 190, 255), "m": (40, 92, 232), "d": (20, 40, 140)},
}
STICK = {"l": (160, 110, 55), "d": (105, 68, 30)}
OUT = (45, 20, 25)


def clamp(v):
    return max(0, min(255, v))


def noisy(base, var):
    d = random.randint(-var, var)
    return tuple(clamp(c + d) for c in base) + (255,)


def fill(w, h, base, var):
    im = Image.new("RGBA", (w, h))
    for y in range(h):
        for x in range(w):
            im.putpixel((x, y), noisy(base, var))
    return im


def ore_tex(gem, deep):
    base = (78, 78, 84) if deep else (127, 127, 127)
    im = fill(16, 16, base, 10)
    pal = GEMS[gem]
    for _ in range(6):
        cx, cy = random.randint(2, 12), random.randint(2, 12)
        pts = [(0, 0), (1, 0), (0, 1), (1, 1)]
        random.shuffle(pts)
        for i, (dx, dy) in enumerate(pts[:random.randint(2, 4)]):
            col = pal["l"] if i == 0 else (pal["m"] if i < 3 else pal["d"])
            im.putpixel((cx + dx, cy + dy), col + (255,))
    return im


def block_tex(gem):
    pal = GEMS[gem]
    im = fill(16, 16, pal["m"], 12)
    for i in range(16):
        for (x, y) in [(i, 0), (0, i)]:
            im.putpixel((x, y), pal["l"] + (255,))
        for (x, y) in [(i, 15), (15, i)]:
            im.putpixel((x, y), pal["d"] + (255,))
    for (x, y) in [(4, 4), (5, 5), (10, 4), (11, 3), (5, 10), (4, 11), (11, 11), (10, 10)]:
        im.putpixel((x, y), pal["l"] + (255,))
    return im


for g in GEMS:
    ore_tex(g, False).save(f"{TEX}/block/{g}_ore.png")
    ore_tex(g, True).save(f"{TEX}/block/deepslate_{g}_ore.png")
    block_tex(g).save(f"{TEX}/block/{g}_block.png")

# item pixel art
def grid():
    return [[None] * 16 for _ in range(16)]


def put(g, x, y, c):
    if 0 <= x < 16 and 0 <= y < 16:
        g[y][x] = c


def outline(g):
    o = [row[:] for row in g]
    for y in range(16):
        for x in range(16):
            if g[y][x] is None:
                for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    nx, ny = x + dx, y + dy
                    if 0 <= nx < 16 and 0 <= ny < 16 and g[ny][nx] is not None:
                        o[y][x] = OUT
                        break
    return o


def save_grid(g, path):
    im = Image.new("RGBA", (16, 16), (0, 0, 0, 0))
    for y in range(16):
        for x in range(16):
            if g[y][x] is not None:
                im.putpixel((x, y), tuple(g[y][x]) + (255,))
    im.save(path)


def handle(g, n=9):
    for i in range(n):
        put(g, 2 + i, 14 - i, STICK["l"] if i % 2 == 0 else STICK["d"])


def shade(pal, x, y):
    # light from top-left
    s = (x + y) % 3
    return pal["l"] if s == 0 else (pal["m"] if s == 1 else pal["d"])


def tool_sword(pal):
    g = grid()
    for i in range(9):
        put(g, 5 + i, 10 - i, pal["m"])
        put(g, 6 + i, 10 - i, pal["l"])
    put(g, 14, 1, pal["l"])
    for (x, y) in [(3, 10), (4, 11), (5, 12), (4, 10), (5, 11)]:
        put(g, x, y, pal["d"])
    put(g, 3, 12, STICK["l"]); put(g, 2, 13, STICK["d"]); put(g, 1, 14, STICK["l"]); put(g, 0, 15, STICK["d"])
    return g


def tool_pick(pal):
    g = grid()
    handle(g, 9)
    cx, cy, r = 6.5, 9.5, 5.0
    for y in range(16):
        for x in range(16):
            dx, dy = x - cx, y - cy
            d = math.hypot(dx, dy)
            ang = math.degrees(math.atan2(dy, dx))
            if abs(d - r) < 0.85 and -125 <= ang <= 20:
                put(g, x, y, shade(pal, x, y))
    return g


def tool_axe(pal):
    g = grid()
    handle(g, 10)
    rows = {2: (8, 11), 3: (7, 12), 4: (8, 13), 5: (9, 12), 6: (10, 11)}
    for y, (a, b) in rows.items():
        for x in range(a, b + 1):
            put(g, x, y, shade(pal, x, y))
    return g


def tool_shovel(pal):
    g = grid()
    handle(g, 9)
    pts = [(11, 2), (12, 2), (10, 3), (11, 3), (12, 3), (13, 3), (10, 4), (11, 4), (12, 4), (13, 4), (11, 5), (12, 5)]
    for (x, y) in pts:
        put(g, x, y, shade(pal, x, y))
    return g


def tool_hoe(pal):
    g = grid()
    handle(g, 10)
    pts = [(8, 2), (9, 2), (10, 2), (11, 2), (12, 2), (8, 3), (9, 3), (12, 3), (13, 3), (8, 4)]
    for (x, y) in pts:
        put(g, x, y, shade(pal, x, y))
    return g


def rect(g, x0, y0, x1, y1, pal):
    for y in range(y0, y1 + 1):
        for x in range(x0, x1 + 1):
            put(g, x, y, shade(pal, x, y))


def hole(g, x0, y0, x1, y1):
    for y in range(y0, y1 + 1):
        for x in range(x0, x1 + 1):
            put(g, x, y, None)


def helmet(pal):
    g = grid()
    rect(g, 4, 3, 11, 4, pal)
    rect(g, 3, 5, 12, 11, pal)
    hole(g, 5, 8, 10, 11)
    return g


def chest(pal):
    g = grid()
    rect(g, 2, 2, 5, 7, pal)
    rect(g, 10, 2, 13, 7, pal)
    rect(g, 4, 2, 11, 13, pal)
    hole(g, 6, 2, 9, 3)
    hole(g, 2, 8, 3, 8)
    return g


def legs(pal):
    g = grid()
    rect(g, 3, 2, 12, 5, pal)
    rect(g, 3, 6, 6, 13, pal)
    rect(g, 9, 6, 12, 13, pal)
    return g


def boots(pal):
    g = grid()
    rect(g, 2, 6, 6, 12, pal)
    rect(g, 9, 6, 13, 12, pal)
    rect(g, 1, 12, 6, 13, pal)
    rect(g, 9, 12, 14, 13, pal)
    return g


def gem(pal):
    g = grid()
    rows = {2: (6, 9), 3: (4, 11), 4: (3, 12), 5: (3, 12), 6: (3, 12), 7: (4, 11), 8: (5, 10), 9: (6, 9), 10: (7, 8)}
    for y, (a, b) in rows.items():
        for x in range(a, b + 1):
            c = pal["l"] if (x < 7 and y < 6) else (pal["d"] if (x > 9 or y > 7) else pal["m"])
            put(g, x, y, c)
    return g


def apple(pal):
    g = grid()
    for y in range(16):
        for x in range(16):
            if math.hypot(x - 7.5, y - 9.0) < 5.2:
                c = pal["l"] if (x - 7.5) + (y - 9.0) < -3 else (pal["d"] if (x - 7.5) + (y - 9.0) > 3 else pal["m"])
                put(g, x, y, c)
    put(g, 8, 3, (90, 60, 25)); put(g, 8, 4, (90, 60, 25))
    put(g, 9, 3, (60, 160, 50)); put(g, 10, 3, (60, 160, 50)); put(g, 10, 2, (60, 160, 50))
    return g


def wand(pal):
    g = grid()
    for i in range(9):
        put(g, 2 + i, 14 - i, STICK["l"] if i % 2 == 0 else STICK["d"])
    for (x, y) in [(11, 3), (12, 3), (10, 4), (11, 4), (12, 4), (13, 4), (11, 5), (12, 5), (11, 2), (12, 2)]:
        put(g, x, y, shade(pal, x, y))
    put(g, 11, 4, pal["l"]); put(g, 14, 1, (255, 255, 255)); put(g, 9, 2, pal["l"])
    return g


R_, S_ = GEMS["ruby"], GEMS["sapphire"]
items = {
    "ruby": gem(R_), "sapphire": gem(S_),
    "ruby_sword": tool_sword(R_), "ruby_pickaxe": tool_pick(R_), "ruby_axe": tool_axe(R_),
    "ruby_shovel": tool_shovel(R_), "ruby_hoe": tool_hoe(R_),
    "ruby_helmet": helmet(R_), "ruby_chestplate": chest(R_), "ruby_leggings": legs(R_), "ruby_boots": boots(R_),
    "ruby_apple": apple(R_), "sapphire_wand": wand(S_),
}
for name, g in items.items():
    save_grid(outline(g), f"{TEX}/item/{name}.png")

# armor layers (64x32)
for layer in (1, 2):
    im = fill(64, 32, GEMS["ruby"]["m"], 16)
    for _ in range(60):
        x, y = random.randint(0, 63), random.randint(0, 31)
        im.putpixel((x, y), GEMS["ruby"]["l"] + (255,))
    for _ in range(40):
        x, y = random.randint(0, 63), random.randint(0, 31)
        im.putpixel((x, y), GEMS["ruby"]["d"] + (255,))
    im.save(f"{TEX}/models/armor/ruby_layer_{layer}.png")

# entity textures
def speckle(im, pal, n):
    w, h = im.size
    for _ in range(n):
        im.putpixel((random.randint(0, w - 1), random.randint(0, h - 1)), random.choice([pal["l"], pal["d"]]) + (255,))

# ruby zombie 64x64
z = fill(64, 64, (150, 28, 44), 14)
speckle(z, GEMS["ruby"], 220)
for (x, y) in [(9, 11), (10, 11), (13, 11), (14, 11)]:
    z.putpixel((x, y), (255, 230, 80, 255))
for x in range(10, 14):
    z.putpixel((x, 14), (40, 5, 10, 255))
z.save(f"{TEX}/entity/ruby_zombie.png")

# gem pig 64x32
p = fill(64, 32, (238, 150, 165), 10)
speckle(p, GEMS["ruby"], 120)
speckle(p, GEMS["sapphire"], 40)
for (x, y) in [(10, 11), (13, 11)]:
    p.putpixel((x, y), (30, 10, 20, 255))
for x in range(17, 21):
    for y in range(17, 20):
        p.putpixel((x, y), noisy((205, 105, 125), 6))
p.putpixel((18, 18), (60, 10, 25, 255)); p.putpixel((20, 18), (60, 10, 25, 255))
p.save(f"{TEX}/entity/gem_pig.png")

# crystal spider 64x32
sp = fill(64, 32, (28, 55, 150), 14)
speckle(sp, GEMS["sapphire"], 200)
sp.save(f"{TEX}/entity/crystal_spider.png")

# README
W(f"{ROOT}/README.md", """# Fun Stuff (NeoForge 1.21.1)

Rubies, sapphires, ruby tools and armor, Ruby Apple, Sapphire Wand, 3 new mobs.
Build: push to GitHub -> Actions -> artifact `funstuff-mod` -> `funstuff-0.1.0.jar`.
""")

print("done")
