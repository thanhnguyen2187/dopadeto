<script lang="ts">
let dialogWaiting: HTMLDialogElement;
let dialogPicking: HTMLDialogElement;
</script>

<h2>Dopa Deto = Dopamine Detox 🧊</h2>
<p>
    Our target is to replace the urge to check social medias/time wasters by
    doing other activities. Feel free to pick one of them below:
</p>
<table>
    <thead>
    <tr>
        <th>Name</th>
        <th>Last Time</th>
        <th>Actions</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>🧘 Meditate</td>
        <td>(n/a)</td>
        <td>
            <button onclick={() => dialogPicking.showModal()}>🚀 Start</button>
            <button>🗑 Remove</button>
        </td>
    </tr>
    <tr>
        <td>🚶 Walk outside</td>
        <td>(n/a)</td>
        <td>
            <button>🏁 Finish</button>
            <button>🗑 Remove</button>
        </td>
    </tr>
    <tr>
        <td>🎸 Play the guitar</td>
        <td>(n/a)</td>
        <td>
            <button>🏳️ Give up</button>
            <button>🗑 Remove</button>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td colspan="3">
            <hr>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td><input type="text"></td>
        <td>(n/a)</td>
        <td>
            <button>➕ Add</button>
        </td>
    </tr>
    </tbody>
</table>
<hr>
<p>
    Or let the app decide it for you in x second(s)!
</p>
<p>
    Good! How about "🧘 Meditate" for "15 minutes"?
</p>
<ul>
    <li>
        <button onclick={() => dialogWaiting.showModal()}>🔥 Quick Start</button>
        When you are ready
    </li>
    <li>
        <button>🔄 Retry</button>
        If that's not what you want
    </li>
</ul>
<p>
    You made it through!! Let's <button>❌ Close</button> the tab and do
    something
    else.
</p>

<dialog bind:this={dialogWaiting}>
    <header>"🧘 Meditate" in progress</header>
    <form method="dialog">
        <p>You have x minutes left...</p>
        <p>
            If you want to stop early, that's fine.<br>
            Today is rough enough already 🫂...
        </p>
        <p>
            <button>🏳️ Give up</button>
        </p>
        <p>Cool! You made it!</p>
        <p>
            <button>🏁 Finish</button>
        </p>
    </form>
</dialog>

<dialog bind:this={dialogPicking}>
    <header>⏱ Let's pick an interval</header>
    <form method="dialog">
        <p>How long would you want the activity be?</p>
        <menu>
            <button onclick={() => dialogWaiting.showModal()}>5 minutes</button>
            <button>15 minutes</button>
            <button>60 minutes</button>
        </menu>
    </form>
</dialog>