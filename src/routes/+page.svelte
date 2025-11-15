<script lang="ts">
	import Card from "$lib/components/Card.svelte";

    let playerName = "冒险者"
</script>

<main class="flex min-h-screen flex-col items-center-safe justify-center bg-gray-900 text-white">

    <h1 class="text-4xl font-bold">迷你地牢</h1>

    <p class="mt-4 text-lg">玩家：{playerName}</p>

    <div class="mt-8 flex gap-4">
        <Card title="攻击" description="造成 3 点伤害" cost={1} iconName="Swords" />
        <Card title="防御" description="获得 3 点格挡" cost={1} iconName="Shield" />
        <Card title="重击" description="消耗所有格挡，造成 8 点伤害" cost={2} iconName="Hammer" />
        <Card title="治疗" description="恢复 5 点生命值" cost={2} iconName="Heart" />
        <Card title="冻结" description="使敌人下回合无法行动" cost={3} iconName="Snowflake" />
        <Card title="快攻" description="造成 1 点伤害" cost={0} iconName="Zap" />
        <Card title="连击" description="连续攻击 2 次，每次造成 2 点伤害" cost={2} iconName="Repeat" />
        <Card title="点燃" description="使敌人每回合损失 2 点生命值，持续 3 回合" cost={3} iconName="Flame" />
    </div>

</main>