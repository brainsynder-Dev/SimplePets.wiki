    pet.commands.*:
        default: false
        children:
            pet.commands.test: true
            pet.commands.debug: true
            pet.commands.generator: true
            pet.commands.help: true
            pet.commands.info: true
            pet.commands.info.debug: true
            pet.commands.inv.other: true
            pet.commands.list: true
            pet.commands.modify: true
            pet.commands.reload: true
            pet.commands.remove.other: true
            pet.commands.summon.other: true
    pet.type.*:
        default: false
        children:
            pet.type.passive: true
            pet.type.hostile: true
    pet.type.passive:
        default: false
        children:
            pet.type.armorstand.*: true
            pet.type.bat.*: true
            pet.type.bee.*: true
            pet.type.cat.*: true
            pet.type.chicken.*: true
            pet.type.cod.*: true
            pet.type.cow.*: true
            pet.type.dolphin.*: true
            pet.type.donkey.*: true
            pet.type.fox.*: true
            pet.type.horse.*: true
            pet.type.irongolem.*: true
            pet.type.llama.*: true
            pet.type.mooshroom.*: true
            pet.type.mule.*: true
            pet.type.ocelot.*: true
            pet.type.panda.*: true
            pet.type.parrot.*: true
            pet.type.pig.*: true
            pet.type.polarbear.*: true
            pet.type.pufferfish.*: true
            pet.type.rabbit.*: true
            pet.type.salmon.*: true
            pet.type.sheep.*: true
            pet.type.snowman.*: true
            pet.type.squid.*: true
            pet.type.strider.*: true
            pet.type.traderllama.*: true
            pet.type.tropicalfish.*: true
            pet.type.turtle.*: true
            pet.type.villager.*: true
            pet.type.wanderingtrader.*: true
            pet.type.wolf.*: true
    pet.type.hostile:
        default: false
        children:
            pet.type.blaze.*: true
            pet.type.cavespider.*: true
            pet.type.creeper.*: true
            pet.type.drowned.*: true
            pet.type.elderguardian.*: true
            pet.type.enderman.*: true
            pet.type.endermite.*: true
            pet.type.evoker.*: true
            pet.type.ghast.*: true
            pet.type.giant.*: true
            pet.type.guardian.*: true
            pet.type.hoglin.*: true
            pet.type.husk.*: true
            pet.type.illusioner.*: true
            pet.type.magmacube.*: true
            pet.type.phantom.*: true
            pet.type.piglin.*: true
            pet.type.piglinbrute.*: true
            pet.type.pigman.*: true
            pet.type.pillager.*: true
            pet.type.ravager.*: true
            pet.type.shulker.*: true
            pet.type.silverfish.*: true
            pet.type.skeleton.*: true
            pet.type.skeletonhorse.*: true
            pet.type.slime.*: true
            pet.type.spider.*: true
            pet.type.stray.*: true
            pet.type.vex.*: true
            pet.type.vindicator.*: true
            pet.type.witch.*: true
            pet.type.wither.*: true
            pet.type.witherskeleton.*: true
            pet.type.zoglin.*: true
            pet.type.zombie.*: true
            pet.type.zombiehorse.*: true
            pet.type.zombievillager.*: true
            pet.type.zombifiedpiglin.*: true


    pet.type.*.data:
        default: false
        children:
            pet.type.armorstand.data.*: true
            pet.type.bat.data.*: true
            pet.type.bee.data.*: true
            pet.type.blaze.data.*: true
            pet.type.cat.data.*: true
            pet.type.cavespider.data.*: true
            pet.type.chicken.data.*: true
            pet.type.cod.data.*: true
            pet.type.cow.data.*: true
            pet.type.creeper.data.*: true
            pet.type.dolphin.data.*: true
            pet.type.donkey.data.*: true
            pet.type.drowned.data.*: true
            pet.type.elderguardian.data.*: true
            pet.type.enderman.data.*: true
            pet.type.endermite.data.*: true
            pet.type.evoker.data.*: true
            pet.type.fox.data.*: true
            pet.type.ghast.data.*: true
            pet.type.giant.data.*: true
            pet.type.guardian.data.*: true
            pet.type.hoglin.data.*: true
            pet.type.horse.data.*: true
            pet.type.husk.data.*: true
            pet.type.illusioner.data.*: true
            pet.type.irongolem.data.*: true
            pet.type.llama.data.*: true
            pet.type.magmacube.data.*: true
            pet.type.mooshroom.data.*: true
            pet.type.mule.data.*: true
            pet.type.ocelot.data.*: true
            pet.type.panda.data.*: true
            pet.type.parrot.data.*: true
            pet.type.phantom.data.*: true
            pet.type.pig.data.*: true
            pet.type.piglin.data.*: true
            pet.type.piglinbrute.data.*: true
            pet.type.pigman.data.*: true
            pet.type.pillager.data.*: true
            pet.type.polarbear.data.*: true
            pet.type.pufferfish.data.*: true
            pet.type.rabbit.data.*: true
            pet.type.ravager.data.*: true
            pet.type.salmon.data.*: true
            pet.type.sheep.data.*: true
            pet.type.shulker.data.*: true
            pet.type.silverfish.data.*: true
            pet.type.skeleton.data.*: true
            pet.type.skeletonhorse.data.*: true
            pet.type.slime.data.*: true
            pet.type.snowman.data.*: true
            pet.type.spider.data.*: true
            pet.type.squid.data.*: true
            pet.type.stray.data.*: true
            pet.type.strider.data.*: true
            pet.type.traderllama.data.*: true
            pet.type.tropicalfish.data.*: true
            pet.type.turtle.data.*: true
            pet.type.vex.data.*: true
            pet.type.villager.data.*: true
            pet.type.vindicator.data.*: true
            pet.type.wanderingtrader.data.*: true
            pet.type.witch.data.*: true
            pet.type.wither.data.*: true
            pet.type.witherskeleton.data.*: true
            pet.type.wolf.data.*: true
            pet.type.zoglin.data.*: true
            pet.type.zombie.data.*: true
            pet.type.zombiehorse.data.*: true
            pet.type.zombievillager.data.*: true
            pet.type.zombifiedpiglin.data.*: true


    pet.type.armorstand.*:
        default: false
        children:
            pet.type.armorstand.fly: true
            pet.type.armorstand.hat: true
            pet.type.armorstand.mount: true
            pet.type.armorstand.data.silent: true
            pet.type.armorstand.data.armor: true
            pet.type.armorstand.data.clone: true
            pet.type.armorstand.data.stand: true
    pet.type.bat.*:
        default: false
        children:
            pet.type.bat.fly: true
            pet.type.bat.hat: true
            pet.type.bat.mount: true
            pet.type.bat.data.silent: true
            pet.type.bat.data.hang: true
    pet.type.bee.*:
        default: false
        children:
            pet.type.bee.fly: true
            pet.type.bee.hat: true
            pet.type.bee.mount: true
            pet.type.bee.data.silent: true
            pet.type.bee.data.age: true
            pet.type.bee.data.angry: true
            pet.type.bee.data.nectar: true
            pet.type.bee.data.stung: true
    pet.type.blaze.*:
        default: false
        children:
            pet.type.blaze.fly: true
            pet.type.blaze.hat: true
            pet.type.blaze.mount: true
            pet.type.blaze.data.silent: true
            pet.type.blaze.data.burning: true
    pet.type.cat.*:
        default: false
        children:
            pet.type.cat.fly: true
            pet.type.cat.hat: true
            pet.type.cat.mount: true
            pet.type.cat.data.silent: true
            pet.type.cat.data.age: true
            pet.type.cat.data.type: true
            pet.type.cat.data.collar: true
            pet.type.cat.data.head_up: true
            pet.type.cat.data.sitting: true
            pet.type.cat.data.tame: true
            pet.type.cat.data.sleep: true
    pet.type.cavespider.*:
        default: false
        children:
            pet.type.cavespider.fly: true
            pet.type.cavespider.hat: true
            pet.type.cavespider.mount: true
            pet.type.cavespider.data.silent: true
    pet.type.chicken.*:
        default: false
        children:
            pet.type.chicken.fly: true
            pet.type.chicken.hat: true
            pet.type.chicken.mount: true
            pet.type.chicken.data.silent: true
            pet.type.chicken.data.age: true
    pet.type.cod.*:
        default: false
        children:
            pet.type.cod.fly: true
            pet.type.cod.hat: true
            pet.type.cod.mount: true
            pet.type.cod.data.silent: true
    pet.type.cow.*:
        default: false
        children:
            pet.type.cow.fly: true
            pet.type.cow.hat: true
            pet.type.cow.mount: true
            pet.type.cow.data.silent: true
            pet.type.cow.data.age: true
    pet.type.creeper.*:
        default: false
        children:
            pet.type.creeper.fly: true
            pet.type.creeper.hat: true
            pet.type.creeper.mount: true
            pet.type.creeper.data.silent: true
            pet.type.creeper.data.powered: true
    pet.type.dolphin.*:
        default: false
        children:
            pet.type.dolphin.fly: true
            pet.type.dolphin.hat: true
            pet.type.dolphin.mount: true
            pet.type.dolphin.data.silent: true
    pet.type.donkey.*:
        default: false
        children:
            pet.type.donkey.fly: true
            pet.type.donkey.hat: true
            pet.type.donkey.mount: true
            pet.type.donkey.data.silent: true
            pet.type.donkey.data.age: true
            pet.type.donkey.data.eating: true
            pet.type.donkey.data.chested: true
            pet.type.donkey.data.saddle: true
    pet.type.drowned.*:
        default: false
        children:
            pet.type.drowned.fly: true
            pet.type.drowned.hat: true
            pet.type.drowned.mount: true
            pet.type.drowned.data.silent: true
            pet.type.drowned.data.age: true
            pet.type.drowned.data.arms: true
            pet.type.drowned.data.shaking: true
    pet.type.elderguardian.*:
        default: false
        children:
            pet.type.elderguardian.fly: true
            pet.type.elderguardian.hat: true
            pet.type.elderguardian.mount: true
            pet.type.elderguardian.data.silent: true
    pet.type.enderman.*:
        default: false
        children:
            pet.type.enderman.fly: true
            pet.type.enderman.hat: true
            pet.type.enderman.mount: true
            pet.type.enderman.data.silent: true
            pet.type.enderman.data.scream: true
    pet.type.endermite.*:
        default: false
        children:
            pet.type.endermite.fly: true
            pet.type.endermite.hat: true
            pet.type.endermite.mount: true
            pet.type.endermite.data.silent: true
    pet.type.evoker.*:
        default: false
        children:
            pet.type.evoker.fly: true
            pet.type.evoker.hat: true
            pet.type.evoker.mount: true
            pet.type.evoker.data.silent: true
            pet.type.evoker.data.spell: true
    pet.type.fox.*:
        default: false
        children:
            pet.type.fox.fly: true
            pet.type.fox.hat: true
            pet.type.fox.mount: true
            pet.type.fox.data.silent: true
            pet.type.fox.data.age: true
            pet.type.fox.data.type: true
            pet.type.fox.data.sitting: true
            pet.type.fox.data.sleep: true
            pet.type.fox.data.headtilt: true
    pet.type.ghast.*:
        default: false
        children:
            pet.type.ghast.fly: true
            pet.type.ghast.hat: true
            pet.type.ghast.mount: true
            pet.type.ghast.data.silent: true
            pet.type.ghast.data.ghastscream: true
    pet.type.giant.*:
        default: false
        children:
            pet.type.giant.fly: true
            pet.type.giant.hat: true
            pet.type.giant.mount: true
            pet.type.giant.data.silent: true
    pet.type.guardian.*:
        default: false
        children:
            pet.type.guardian.fly: true
            pet.type.guardian.hat: true
            pet.type.guardian.mount: true
            pet.type.guardian.data.silent: true
    pet.type.hoglin.*:
        default: false
        children:
            pet.type.hoglin.fly: true
            pet.type.hoglin.hat: true
            pet.type.hoglin.mount: true
            pet.type.hoglin.data.silent: true
            pet.type.hoglin.data.age: true
            pet.type.hoglin.data.shaking: true
    pet.type.horse.*:
        default: false
        children:
            pet.type.horse.fly: true
            pet.type.horse.hat: true
            pet.type.horse.mount: true
            pet.type.horse.data.silent: true
            pet.type.horse.data.age: true
            pet.type.horse.data.horsearmor: true
            pet.type.horse.data.horsecolor: true
            pet.type.horse.data.horsestyle: true
            pet.type.horse.data.saddle: true
            pet.type.horse.data.eating: true
    pet.type.husk.*:
        default: false
        children:
            pet.type.husk.fly: true
            pet.type.husk.hat: true
            pet.type.husk.mount: true
            pet.type.husk.data.silent: true
            pet.type.husk.data.age: true
            pet.type.husk.data.arms: true
            pet.type.husk.data.shaking: true
    pet.type.illusioner.*:
        default: false
        children:
            pet.type.illusioner.fly: true
            pet.type.illusioner.hat: true
            pet.type.illusioner.mount: true
            pet.type.illusioner.data.silent: true
            pet.type.illusioner.data.spell: true
    pet.type.irongolem.*:
        default: false
        children:
            pet.type.irongolem.fly: true
            pet.type.irongolem.hat: true
            pet.type.irongolem.mount: true
            pet.type.irongolem.data.silent: true
    pet.type.llama.*:
        default: false
        children:
            pet.type.llama.fly: true
            pet.type.llama.hat: true
            pet.type.llama.mount: true
            pet.type.llama.data.silent: true
            pet.type.llama.data.age: true
            pet.type.llama.data.chested: true
            pet.type.llama.data.color: true
            pet.type.llama.data.llamacolor: true
    pet.type.magmacube.*:
        default: false
        children:
            pet.type.magmacube.fly: true
            pet.type.magmacube.hat: true
            pet.type.magmacube.mount: true
            pet.type.magmacube.data.silent: true
            pet.type.magmacube.data.size1: true
            pet.type.magmacube.data.size2: true
            pet.type.magmacube.data.size3: true
            pet.type.magmacube.data.size4: true
    pet.type.mooshroom.*:
        default: false
        children:
            pet.type.mooshroom.fly: true
            pet.type.mooshroom.hat: true
            pet.type.mooshroom.mount: true
            pet.type.mooshroom.data.silent: true
            pet.type.mooshroom.data.age: true
            pet.type.mooshroom.data.type: true
    pet.type.mule.*:
        default: false
        children:
            pet.type.mule.fly: true
            pet.type.mule.hat: true
            pet.type.mule.mount: true
            pet.type.mule.data.silent: true
            pet.type.mule.data.age: true
            pet.type.mule.data.eating: true
            pet.type.mule.data.chested: true
            pet.type.mule.data.saddle: true
    pet.type.ocelot.*:
        default: false
        children:
            pet.type.ocelot.fly: true
            pet.type.ocelot.hat: true
            pet.type.ocelot.mount: true
            pet.type.ocelot.data.silent: true
            pet.type.ocelot.data.age: true
            pet.type.ocelot.data.ocelot: true
            pet.type.ocelot.data.sitting: true
            pet.type.ocelot.data.tame: true
    pet.type.panda.*:
        default: false
        children:
            pet.type.panda.fly: true
            pet.type.panda.hat: true
            pet.type.panda.mount: true
            pet.type.panda.data.silent: true
            pet.type.panda.data.age: true
            pet.type.panda.data.sleeping: true
            pet.type.panda.data.gene: true
            pet.type.panda.data.sitting: true
    pet.type.parrot.*:
        default: false
        children:
            pet.type.parrot.fly: true
            pet.type.parrot.hat: true
            pet.type.parrot.mount: true
            pet.type.parrot.data.silent: true
            pet.type.parrot.data.parrotcolor: true
            pet.type.parrot.data.rainbow: true
            pet.type.parrot.data.sitting: true
    pet.type.phantom.*:
        default: false
        children:
            pet.type.phantom.fly: true
            pet.type.phantom.hat: true
            pet.type.phantom.mount: true
            pet.type.phantom.data.silent: true
            pet.type.phantom.data.size1: true
            pet.type.phantom.data.size2: true
            pet.type.phantom.data.size3: true
            pet.type.phantom.data.size4: true
    pet.type.pig.*:
        default: false
        children:
            pet.type.pig.fly: true
            pet.type.pig.hat: true
            pet.type.pig.mount: true
            pet.type.pig.data.silent: true
            pet.type.pig.data.age: true
            pet.type.pig.data.saddle: true
    pet.type.piglin.*:
        default: false
        children:
            pet.type.piglin.fly: true
            pet.type.piglin.hat: true
            pet.type.piglin.mount: true
            pet.type.piglin.data.silent: true
            pet.type.piglin.data.age: true
            pet.type.piglin.data.dancing: true
            pet.type.piglin.data.shaking: true
            pet.type.piglin.data.charging: true
    pet.type.piglinbrute.*:
        default: false
        children:
            pet.type.piglinbrute.fly: true
            pet.type.piglinbrute.hat: true
            pet.type.piglinbrute.mount: true
            pet.type.piglinbrute.data.silent: true
            pet.type.piglinbrute.data.shaking: true
    pet.type.pigman.*:  # only supported from v1_8_r3 -> v1_15_r1
        default: false
        children:
            pet.type.pigman.fly: true
            pet.type.pigman.hat: true
            pet.type.pigman.mount: true
            pet.type.pigman.data.silent: true
            pet.type.pigman.data.age: true
            pet.type.pigman.data.arms: true
            pet.type.pigman.data.shaking: true
    pet.type.pillager.*:
        default: false
        children:
            pet.type.pillager.fly: true
            pet.type.pillager.hat: true
            pet.type.pillager.mount: true
            pet.type.pillager.data.silent: true
    pet.type.polarbear.*:
        default: false
        children:
            pet.type.polarbear.fly: true
            pet.type.polarbear.hat: true
            pet.type.polarbear.mount: true
            pet.type.polarbear.data.silent: true
            pet.type.polarbear.data.age: true
            pet.type.polarbear.data.stand: true
    pet.type.pufferfish.*:
        default: false
        children:
            pet.type.pufferfish.fly: true
            pet.type.pufferfish.hat: true
            pet.type.pufferfish.mount: true
            pet.type.pufferfish.data.silent: true
            pet.type.pufferfish.data.puffersize: true
    pet.type.rabbit.*:
        default: false
        children:
            pet.type.rabbit.fly: true
            pet.type.rabbit.hat: true
            pet.type.rabbit.mount: true
            pet.type.rabbit.data.silent: true
            pet.type.rabbit.data.age: true
            pet.type.rabbit.data.rabbitcolor: true
    pet.type.ravager.*:
        default: false
        children:
            pet.type.ravager.fly: true
            pet.type.ravager.hat: true
            pet.type.ravager.mount: true
            pet.type.ravager.data.silent: true
    pet.type.salmon.*:
        default: false
        children:
            pet.type.salmon.fly: true
            pet.type.salmon.hat: true
            pet.type.salmon.mount: true
            pet.type.salmon.data.silent: true
    pet.type.sheep.*:
        default: false
        children:
            pet.type.sheep.fly: true
            pet.type.sheep.hat: true
            pet.type.sheep.mount: true
            pet.type.sheep.data.silent: true
            pet.type.sheep.data.age: true
            pet.type.sheep.data.color: true
            pet.type.sheep.data.rainbow: true
            pet.type.sheep.data.shear: true
    pet.type.shulker.*:
        default: false
        children:
            pet.type.shulker.fly: true
            pet.type.shulker.hat: true
            pet.type.shulker.mount: true
            pet.type.shulker.data.silent: true
            pet.type.shulker.data.rainbow: true
            pet.type.shulker.data.shulkerclosed: true
            pet.type.shulker.data.shulkercolor: true
    pet.type.silverfish.*:
        default: false
        children:
            pet.type.silverfish.fly: true
            pet.type.silverfish.hat: true
            pet.type.silverfish.mount: true
            pet.type.silverfish.data.silent: true
    pet.type.skeleton.*:
        default: false
        children:
            pet.type.skeleton.fly: true
            pet.type.skeleton.hat: true
            pet.type.skeleton.mount: true
            pet.type.skeleton.data.silent: true
            pet.type.skeleton.data.arms: true
    pet.type.skeletonhorse.*:
        default: false
        children:
            pet.type.skeletonhorse.fly: true
            pet.type.skeletonhorse.hat: true
            pet.type.skeletonhorse.mount: true
            pet.type.skeletonhorse.data.silent: true
            pet.type.skeletonhorse.data.age: true
            pet.type.skeletonhorse.data.eating: true
            pet.type.skeletonhorse.data.saddle: true
    pet.type.slime.*:
        default: false
        children:
            pet.type.slime.fly: true
            pet.type.slime.hat: true
            pet.type.slime.mount: true
            pet.type.slime.data.silent: true
            pet.type.slime.data.size1: true
            pet.type.slime.data.size2: true
            pet.type.slime.data.size3: true
            pet.type.slime.data.size4: true
    pet.type.snowman.*:
        default: false
        children:
            pet.type.snowman.fly: true
            pet.type.snowman.hat: true
            pet.type.snowman.mount: true
            pet.type.snowman.data.silent: true
            pet.type.snowman.data.pumpkin: true
    pet.type.spider.*:
        default: false
        children:
            pet.type.spider.fly: true
            pet.type.spider.hat: true
            pet.type.spider.mount: true
            pet.type.spider.data.silent: true
    pet.type.squid.*:
        default: false
        children:
            pet.type.squid.fly: true
            pet.type.squid.hat: true
            pet.type.squid.mount: true
            pet.type.squid.data.silent: true
    pet.type.stray.*:
        default: false
        children:
            pet.type.stray.fly: true
            pet.type.stray.hat: true
            pet.type.stray.mount: true
            pet.type.stray.data.silent: true
            pet.type.stray.data.arms: true
    pet.type.strider.*:
        default: false
        children:
            pet.type.strider.fly: true
            pet.type.strider.hat: true
            pet.type.strider.mount: true
            pet.type.strider.data.silent: true
            pet.type.strider.data.age: true
            pet.type.strider.data.saddle: true
    pet.type.traderllama.*:
        default: false
        children:
            pet.type.traderllama.fly: true
            pet.type.traderllama.hat: true
            pet.type.traderllama.mount: true
            pet.type.traderllama.data.silent: true
            pet.type.traderllama.data.age: true
            pet.type.traderllama.data.chested: true
            pet.type.traderllama.data.color: true
            pet.type.traderllama.data.llamacolor: true
    pet.type.tropicalfish.*:
        default: false
        children:
            pet.type.tropicalfish.fly: true
            pet.type.tropicalfish.hat: true
            pet.type.tropicalfish.mount: true
            pet.type.tropicalfish.data.silent: true
            pet.type.tropicalfish.data.bodycolor: true
            pet.type.tropicalfish.data.pattern: true
            pet.type.tropicalfish.data.patterncolor: true
    pet.type.turtle.*:
        default: false
        children:
            pet.type.turtle.fly: true
            pet.type.turtle.hat: true
            pet.type.turtle.mount: true
            pet.type.turtle.data.silent: true
            pet.type.turtle.data.age: true
    pet.type.vex.*:
        default: false
        children:
            pet.type.vex.fly: true
            pet.type.vex.hat: true
            pet.type.vex.mount: true
            pet.type.vex.data.silent: true
            pet.type.vex.data.powered: true
    pet.type.villager.*:
        default: false
        children:
            pet.type.villager.fly: true
            pet.type.villager.hat: true
            pet.type.villager.mount: true
            pet.type.villager.data.silent: true
            pet.type.villager.data.age: true
            pet.type.villager.data.profession: true
            pet.type.villager.data.type: true
            pet.type.villager.data.biome: true
            pet.type.villager.data.level: true
    pet.type.vindicator.*:
        default: false
        children:
            pet.type.vindicator.fly: true
            pet.type.vindicator.hat: true
            pet.type.vindicator.mount: true
            pet.type.vindicator.data.silent: true
            pet.type.vindicator.data.johnny: true
    pet.type.wanderingtrader.*:
        default: false
        children:
            pet.type.wanderingtrader.fly: true
            pet.type.wanderingtrader.hat: true
            pet.type.wanderingtrader.mount: true
            pet.type.wanderingtrader.data.silent: true
    pet.type.witch.*:
        default: false
        children:
            pet.type.witch.fly: true
            pet.type.witch.hat: true
            pet.type.witch.mount: true
            pet.type.witch.data.silent: true
            pet.type.witch.data.potion: true
    pet.type.wither.*:
        default: false
        children:
            pet.type.wither.fly: true
            pet.type.wither.hat: true
            pet.type.wither.mount: true
            pet.type.wither.data.silent: true
            pet.type.wither.data.withershield: true
            pet.type.wither.data.withersize: true
    pet.type.witherskeleton.*:
        default: false
        children:
            pet.type.witherskeleton.fly: true
            pet.type.witherskeleton.hat: true
            pet.type.witherskeleton.mount: true
            pet.type.witherskeleton.data.silent: true
            pet.type.witherskeleton.data.arms: true
    pet.type.wolf.*:
        default: false
        children:
            pet.type.wolf.fly: true
            pet.type.wolf.hat: true
            pet.type.wolf.mount: true
            pet.type.wolf.data.silent: true
            pet.type.wolf.data.age: true
            pet.type.wolf.data.angry: true
            pet.type.wolf.data.color: true
            pet.type.wolf.data.sitting: true
            pet.type.wolf.data.tame: true
            pet.type.wolf.data.tilt: true
    pet.type.zoglin.*:
        default: false
        children:
            pet.type.zoglin.fly: true
            pet.type.zoglin.hat: true
            pet.type.zoglin.mount: true
            pet.type.zoglin.data.silent: true
            pet.type.zoglin.data.age: true
    pet.type.zombie.*:
        default: false
        children:
            pet.type.zombie.fly: true
            pet.type.zombie.hat: true
            pet.type.zombie.mount: true
            pet.type.zombie.data.silent: true
            pet.type.zombie.data.age: true
            pet.type.zombie.data.arms: true
            pet.type.zombie.data.shaking: true
    pet.type.zombiehorse.*:
        default: false
        children:
            pet.type.zombiehorse.fly: true
            pet.type.zombiehorse.hat: true
            pet.type.zombiehorse.mount: true
            pet.type.zombiehorse.data.silent: true
            pet.type.zombiehorse.data.age: true
            pet.type.zombiehorse.data.eating: true
            pet.type.zombiehorse.data.saddle: true
    pet.type.zombievillager.*:
        default: false
        children:
            pet.type.zombievillager.fly: true
            pet.type.zombievillager.hat: true
            pet.type.zombievillager.mount: true
            pet.type.zombievillager.data.silent: true
            pet.type.zombievillager.data.age: true
            pet.type.zombievillager.data.profession: true
            pet.type.zombievillager.data.type: true
            pet.type.zombievillager.data.biome: true
            pet.type.zombievillager.data.level: true
            pet.type.zombievillager.data.arms: true
            pet.type.zombievillager.data.shaking: true
    pet.type.zombifiedpiglin.*:
        default: false
        children:
            pet.type.zombifiedpiglin.fly: true
            pet.type.zombifiedpiglin.hat: true
            pet.type.zombifiedpiglin.mount: true
            pet.type.zombifiedpiglin.data.silent: true
            pet.type.zombifiedpiglin.data.age: true
            pet.type.zombifiedpiglin.data.arms: true


    pet.type.armorstand.data.*:
        default: false
        children:
            pet.type.armorstand.data.silent: true
            pet.type.armorstand.data.armor: true
            pet.type.armorstand.data.clone: true
            pet.type.armorstand.data.stand: true
    pet.type.bat.data.*:
        default: false
        children:
            pet.type.bat.data.silent: true
            pet.type.bat.data.hang: true
    pet.type.bee.data.*:
        default: false
        children:
            pet.type.bee.data.silent: true
            pet.type.bee.data.age: true
            pet.type.bee.data.angry: true
            pet.type.bee.data.nectar: true
            pet.type.bee.data.stung: true
    pet.type.blaze.data.*:
        default: false
        children:
            pet.type.blaze.data.silent: true
            pet.type.blaze.data.burning: true
    pet.type.cat.data.*:
        default: false
        children:
            pet.type.cat.data.silent: true
            pet.type.cat.data.age: true
            pet.type.cat.data.type: true
            pet.type.cat.data.collar: true
            pet.type.cat.data.head_up: true
            pet.type.cat.data.sitting: true
            pet.type.cat.data.tame: true
            pet.type.cat.data.sleep: true
    pet.type.cavespider.data.*:
        default: false
        children:
            pet.type.cavespider.data.silent: true
    pet.type.chicken.data.*:
        default: false
        children:
            pet.type.chicken.data.silent: true
            pet.type.chicken.data.age: true
    pet.type.cod.data.*:
        default: false
        children:
            pet.type.cod.data.silent: true
    pet.type.cow.data.*:
        default: false
        children:
            pet.type.cow.data.silent: true
            pet.type.cow.data.age: true
    pet.type.creeper.data.*:
        default: false
        children:
            pet.type.creeper.data.silent: true
            pet.type.creeper.data.powered: true
    pet.type.dolphin.data.*:
        default: false
        children:
            pet.type.dolphin.data.silent: true
    pet.type.donkey.data.*:
        default: false
        children:
            pet.type.donkey.data.silent: true
            pet.type.donkey.data.age: true
            pet.type.donkey.data.eating: true
            pet.type.donkey.data.chested: true
            pet.type.donkey.data.saddle: true
    pet.type.drowned.data.*:
        default: false
        children:
            pet.type.drowned.data.silent: true
            pet.type.drowned.data.age: true
            pet.type.drowned.data.arms: true
            pet.type.drowned.data.shaking: true
    pet.type.elderguardian.data.*:
        default: false
        children:
            pet.type.elderguardian.data.silent: true
    pet.type.enderman.data.*:
        default: false
        children:
            pet.type.enderman.data.silent: true
            pet.type.enderman.data.scream: true
    pet.type.endermite.data.*:
        default: false
        children:
            pet.type.endermite.data.silent: true
    pet.type.evoker.data.*:
        default: false
        children:
            pet.type.evoker.data.silent: true
            pet.type.evoker.data.spell: true
    pet.type.fox.data.*:
        default: false
        children:
            pet.type.fox.data.silent: true
            pet.type.fox.data.age: true
            pet.type.fox.data.type: true
            pet.type.fox.data.sitting: true
            pet.type.fox.data.sleep: true
            pet.type.fox.data.headtilt: true
    pet.type.ghast.data.*:
        default: false
        children:
            pet.type.ghast.data.silent: true
            pet.type.ghast.data.ghastscream: true
    pet.type.giant.data.*:
        default: false
        children:
            pet.type.giant.data.silent: true
    pet.type.guardian.data.*:
        default: false
        children:
            pet.type.guardian.data.silent: true
    pet.type.hoglin.data.*:
        default: false
        children:
            pet.type.hoglin.data.silent: true
            pet.type.hoglin.data.age: true
            pet.type.hoglin.data.shaking: true
    pet.type.horse.data.*:
        default: false
        children:
            pet.type.horse.data.silent: true
            pet.type.horse.data.age: true
            pet.type.horse.data.horsearmor: true
            pet.type.horse.data.horsecolor: true
            pet.type.horse.data.horsestyle: true
            pet.type.horse.data.saddle: true
            pet.type.horse.data.eating: true
    pet.type.husk.data.*:
        default: false
        children:
            pet.type.husk.data.silent: true
            pet.type.husk.data.age: true
            pet.type.husk.data.arms: true
            pet.type.husk.data.shaking: true
    pet.type.illusioner.data.*:
        default: false
        children:
            pet.type.illusioner.data.silent: true
            pet.type.illusioner.data.spell: true
    pet.type.irongolem.data.*:
        default: false
        children:
            pet.type.irongolem.data.silent: true
    pet.type.llama.data.*:
        default: false
        children:
            pet.type.llama.data.silent: true
            pet.type.llama.data.age: true
            pet.type.llama.data.chested: true
            pet.type.llama.data.color: true
            pet.type.llama.data.llamacolor: true
    pet.type.magmacube.data.*:
        default: false
        children:
            pet.type.magmacube.data.silent: true
            pet.type.magmacube.data.size1: true
            pet.type.magmacube.data.size2: true
            pet.type.magmacube.data.size3: true
            pet.type.magmacube.data.size4: true
    pet.type.mooshroom.data.*:
        default: false
        children:
            pet.type.mooshroom.data.silent: true
            pet.type.mooshroom.data.age: true
            pet.type.mooshroom.data.type: true
    pet.type.mule.data.*:
        default: false
        children:
            pet.type.mule.data.silent: true
            pet.type.mule.data.age: true
            pet.type.mule.data.eating: true
            pet.type.mule.data.chested: true
            pet.type.mule.data.saddle: true
    pet.type.ocelot.data.*:
        default: false
        children:
            pet.type.ocelot.data.silent: true
            pet.type.ocelot.data.age: true
            pet.type.ocelot.data.ocelot: true
            pet.type.ocelot.data.sitting: true
            pet.type.ocelot.data.tame: true
    pet.type.panda.data.*:
        default: false
        children:
            pet.type.panda.data.silent: true
            pet.type.panda.data.age: true
            pet.type.panda.data.sleeping: true
            pet.type.panda.data.gene: true
            pet.type.panda.data.sitting: true
    pet.type.parrot.data.*:
        default: false
        children:
            pet.type.parrot.data.silent: true
            pet.type.parrot.data.parrotcolor: true
            pet.type.parrot.data.rainbow: true
            pet.type.parrot.data.sitting: true
    pet.type.phantom.data.*:
        default: false
        children:
            pet.type.phantom.data.silent: true
            pet.type.phantom.data.size1: true
            pet.type.phantom.data.size2: true
            pet.type.phantom.data.size3: true
            pet.type.phantom.data.size4: true
    pet.type.pig.data.*:
        default: false
        children:
            pet.type.pig.data.silent: true
            pet.type.pig.data.age: true
            pet.type.pig.data.saddle: true
    pet.type.piglin.data.*:
        default: false
        children:
            pet.type.piglin.data.silent: true
            pet.type.piglin.data.age: true
            pet.type.piglin.data.dancing: true
            pet.type.piglin.data.shaking: true
            pet.type.piglin.data.charging: true
    pet.type.piglinbrute.data.*:
        default: false
        children:
            pet.type.piglinbrute.data.silent: true
            pet.type.piglinbrute.data.shaking: true
    pet.type.pigman.data.*:
        default: false
        children:
            pet.type.pigman.data.silent: true
            pet.type.pigman.data.age: true
            pet.type.pigman.data.arms: true
            pet.type.pigman.data.shaking: true
    pet.type.pillager.data.*:
        default: false
        children:
            pet.type.pillager.data.silent: true
    pet.type.polarbear.data.*:
        default: false
        children:
            pet.type.polarbear.data.silent: true
            pet.type.polarbear.data.age: true
            pet.type.polarbear.data.stand: true
    pet.type.pufferfish.data.*:
        default: false
        children:
            pet.type.pufferfish.data.silent: true
            pet.type.pufferfish.data.puffersize: true
    pet.type.rabbit.data.*:
        default: false
        children:
            pet.type.rabbit.data.silent: true
            pet.type.rabbit.data.age: true
            pet.type.rabbit.data.rabbitcolor: true
    pet.type.ravager.data.*:
        default: false
        children:
            pet.type.ravager.data.silent: true
    pet.type.salmon.data.*:
        default: false
        children:
            pet.type.salmon.data.silent: true
    pet.type.sheep.data.*:
        default: false
        children:
            pet.type.sheep.data.silent: true
            pet.type.sheep.data.age: true
            pet.type.sheep.data.color: true
            pet.type.sheep.data.rainbow: true
            pet.type.sheep.data.shear: true
    pet.type.shulker.data.*:
        default: false
        children:
            pet.type.shulker.data.silent: true
            pet.type.shulker.data.rainbow: true
            pet.type.shulker.data.shulkerclosed: true
            pet.type.shulker.data.shulkercolor: true
    pet.type.silverfish.data.*:
        default: false
        children:
            pet.type.silverfish.data.silent: true
    pet.type.skeleton.data.*:
        default: false
        children:
            pet.type.skeleton.data.silent: true
            pet.type.skeleton.data.arms: true
    pet.type.skeletonhorse.data.*:
        default: false
        children:
            pet.type.skeletonhorse.data.silent: true
            pet.type.skeletonhorse.data.age: true
            pet.type.skeletonhorse.data.eating: true
            pet.type.skeletonhorse.data.saddle: true
    pet.type.slime.data.*:
        default: false
        children:
            pet.type.slime.data.silent: true
            pet.type.slime.data.size1: true
            pet.type.slime.data.size2: true
            pet.type.slime.data.size3: true
            pet.type.slime.data.size4: true
    pet.type.snowman.data.*:
        default: false
        children:
            pet.type.snowman.data.silent: true
            pet.type.snowman.data.pumpkin: true
    pet.type.spider.data.*:
        default: false
        children:
            pet.type.spider.data.silent: true
    pet.type.squid.data.*:
        default: false
        children:
            pet.type.squid.data.silent: true
    pet.type.stray.data.*:
        default: false
        children:
            pet.type.stray.data.silent: true
            pet.type.stray.data.arms: true
    pet.type.strider.data.*:
        default: false
        children:
            pet.type.strider.data.silent: true
            pet.type.strider.data.age: true
            pet.type.strider.data.saddle: true
    pet.type.traderllama.data.*:
        default: false
        children:
            pet.type.traderllama.data.silent: true
            pet.type.traderllama.data.age: true
            pet.type.traderllama.data.chested: true
            pet.type.traderllama.data.color: true
            pet.type.traderllama.data.llamacolor: true
    pet.type.tropicalfish.data.*:
        default: false
        children:
            pet.type.tropicalfish.data.silent: true
            pet.type.tropicalfish.data.bodycolor: true
            pet.type.tropicalfish.data.pattern: true
            pet.type.tropicalfish.data.patterncolor: true
    pet.type.turtle.data.*:
        default: false
        children:
            pet.type.turtle.data.silent: true
            pet.type.turtle.data.age: true
    pet.type.vex.data.*:
        default: false
        children:
            pet.type.vex.data.silent: true
            pet.type.vex.data.powered: true
    pet.type.villager.data.*:
        default: false
        children:
            pet.type.villager.data.silent: true
            pet.type.villager.data.age: true
            pet.type.villager.data.profession: true
            pet.type.villager.data.type: true
            pet.type.villager.data.biome: true
            pet.type.villager.data.level: true
    pet.type.vindicator.data.*:
        default: false
        children:
            pet.type.vindicator.data.silent: true
            pet.type.vindicator.data.johnny: true
    pet.type.wanderingtrader.data.*:
        default: false
        children:
            pet.type.wanderingtrader.data.silent: true
    pet.type.witch.data.*:
        default: false
        children:
            pet.type.witch.data.silent: true
            pet.type.witch.data.potion: true
    pet.type.wither.data.*:
        default: false
        children:
            pet.type.wither.data.silent: true
            pet.type.wither.data.withershield: true
            pet.type.wither.data.withersize: true
    pet.type.witherskeleton.data.*:
        default: false
        children:
            pet.type.witherskeleton.data.silent: true
            pet.type.witherskeleton.data.arms: true
    pet.type.wolf.data.*:
        default: false
        children:
            pet.type.wolf.data.silent: true
            pet.type.wolf.data.age: true
            pet.type.wolf.data.angry: true
            pet.type.wolf.data.color: true
            pet.type.wolf.data.sitting: true
            pet.type.wolf.data.tame: true
            pet.type.wolf.data.tilt: true
    pet.type.zoglin.data.*:
        default: false
        children:
            pet.type.zoglin.data.silent: true
            pet.type.zoglin.data.age: true
    pet.type.zombie.data.*:
        default: false
        children:
            pet.type.zombie.data.silent: true
            pet.type.zombie.data.age: true
            pet.type.zombie.data.arms: true
            pet.type.zombie.data.shaking: true
    pet.type.zombiehorse.data.*:
        default: false
        children:
            pet.type.zombiehorse.data.silent: true
            pet.type.zombiehorse.data.age: true
            pet.type.zombiehorse.data.eating: true
            pet.type.zombiehorse.data.saddle: true
    pet.type.zombievillager.data.*:
        default: false
        children:
            pet.type.zombievillager.data.silent: true
            pet.type.zombievillager.data.age: true
            pet.type.zombievillager.data.profession: true
            pet.type.zombievillager.data.type: true
            pet.type.zombievillager.data.biome: true
            pet.type.zombievillager.data.level: true
            pet.type.zombievillager.data.arms: true
            pet.type.zombievillager.data.shaking: true
    pet.type.zombifiedpiglin.data.*:
        default: false
        children:
            pet.type.zombifiedpiglin.data.silent: true
            pet.type.zombifiedpiglin.data.age: true
            pet.type.zombifiedpiglin.data.arms: true

