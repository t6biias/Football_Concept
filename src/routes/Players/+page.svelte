<script>
    let { data } = $props();
</script>

<h1>Players Page</h1>
<ul>
    {#each data.players as player}
        <li>{player.first_name} - {player.email}</li>
    {/each}
</ul>