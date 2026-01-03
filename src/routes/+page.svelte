<script lang="ts">
	let state: 'setup' | 'assigning' | 'revealed' = 'setup';
	let numPlayers = 0;
	let assignments: ('impostor' | 'crew')[] = [];
	let currentAssignmentIndex = 0;
	let currentAssignment: 'impostor' | 'crew' | null = null;

	function startGame() {
		if (numPlayers < 2) {
			alert('Please enter at least 2 players');
			return;
		}

		// Create assignments array with one impostor and rest crew
		assignments = Array(numPlayers).fill('crew');
		const impostorIndex = Math.floor(Math.random() * numPlayers);
		assignments[impostorIndex] = 'impostor';

		// Shuffle assignments
		for (let i = assignments.length - 1; i > 0; i--) {
			const j = Math.floor(Math.random() * (i + 1));
			[assignments[i], assignments[j]] = [assignments[j], assignments[i]];
		}

		currentAssignmentIndex = 0;
		state = 'assigning';
	}

	function getAssignment() {
		currentAssignment = assignments[currentAssignmentIndex];
		state = 'revealed';
	}

	function confirmAndNext() {
		currentAssignment = null;
		currentAssignmentIndex++;

		if (currentAssignmentIndex >= assignments.length) {
			// All assignments complete, reset to setup
			state = 'setup';
			numPlayers = 0;
			assignments = [];
			currentAssignmentIndex = 0;
		} else {
			state = 'assigning';
		}
	}

	$: assignmentsRemaining = assignments.length - currentAssignmentIndex;
</script>

<div class="container">
	{#if state === 'setup'}
		<div class="setup">
			<h1>Impostor Assignment</h1>
			<label for="numPlayers">
				Number of Players:
				<input
					id="numPlayers"
					type="number"
					min="2"
					bind:value={numPlayers}
					placeholder="Enter number of players"
				/>
			</label>
			<button on:click={startGame}>Start Game</button>
		</div>
	{:else if state === 'assigning'}
		<div class="assigning">
			<h2>Assignments Remaining: {assignmentsRemaining}</h2>
			<button class="get-assignment" on:click={getAssignment}>Get Assignment</button>
		</div>
	{:else if state === 'revealed'}
		<div class="revealed">
			<h2>Assignments Remaining: {assignmentsRemaining}</h2>
			<div class="assignment {currentAssignment}">
				{currentAssignment === 'impostor' ? 'IMPOSTOR' : 'CREW'}
			</div>
			<button on:click={confirmAndNext}>OK</button>
		</div>
	{/if}
</div>

<style>
	.container {
		display: flex;
		justify-content: center;
		align-items: center;
		min-height: 100vh;
		padding: 2rem;
		text-align: center;
	}

	.setup,
	.assigning,
	.revealed {
		max-width: 500px;
		width: 100%;
	}

	h1 {
		font-size: 2.5rem;
		margin-bottom: 2rem;
		color: #333;
	}

	h2 {
		font-size: 1.5rem;
		margin-bottom: 2rem;
		color: #555;
	}

	label {
		display: block;
		margin-bottom: 1.5rem;
		font-size: 1.2rem;
		color: #555;
	}

	input[type='number'] {
		display: block;
		width: 100%;
		padding: 1rem;
		margin-top: 0.5rem;
		font-size: 1.5rem;
		border: 2px solid #ddd;
		border-radius: 8px;
		text-align: center;
	}

	input[type='number']:focus {
		outline: none;
		border-color: #4a9eff;
	}

	button {
		padding: 1rem 2rem;
		font-size: 1.2rem;
		background-color: #4a9eff;
		color: white;
		border: none;
		border-radius: 8px;
		cursor: pointer;
		transition: background-color 0.2s;
	}

	button:hover {
		background-color: #357abd;
	}

	button:active {
		transform: scale(0.98);
	}

	.get-assignment {
		padding: 2rem 3rem;
		font-size: 1.5rem;
	}

	.assignment {
		padding: 3rem;
		margin-bottom: 2rem;
		font-size: 3rem;
		font-weight: bold;
		border-radius: 12px;
		animation: reveal 0.5s ease-out;
	}

	.assignment.impostor {
		background-color: #ff4444;
		color: white;
	}

	.assignment.crew {
		background-color: #44ff44;
		color: #333;
	}

	@keyframes reveal {
		from {
			opacity: 0;
			transform: scale(0.8);
		}
		to {
			opacity: 1;
			transform: scale(1);
		}
	}
</style>
