<script lang="ts">
import { onMount } from "svelte";
import {
	argon2id,
	bcrypt,
	md5,
	sha1,
	sha256,
	sha512,
} from "hash-wasm";

type Status = "idle" | "computing" | "done" | "error";
type Result = { hash: string; time: number; status: Status };

const algoMeta = {
	md5: {
		name: "MD5",
		year: 1992,
		safety: "broken",
		note: "別用。已破解,GPU 每秒能算數百億次。",
	},
	sha1: {
		name: "SHA-1",
		year: 1995,
		safety: "broken",
		note: "別用。已被找到實際碰撞。",
	},
	sha256: {
		name: "SHA-256",
		year: 2001,
		safety: "fast",
		note: "本身沒問題,但不適合存密碼 — 太快,GPU 暴力可破解。",
	},
	sha512: {
		name: "SHA-512",
		year: 2001,
		safety: "fast",
		note: "同 SHA-256,不適合存密碼。",
	},
	bcrypt: {
		name: "bcrypt",
		year: 1999,
		safety: "ok",
		note: "OK 但有點老。OWASP 仍接受,新案首選 Argon2id。",
	},
	argon2: {
		name: "Argon2id",
		year: 2015,
		safety: "best",
		note: "2026 推薦。Password Hashing Competition 冠軍,OWASP 首選。",
	},
} as const;

type AlgoKey = keyof typeof algoMeta;

let password = $state("hello world");
let salt = $state("");

let bcryptCost = $state(10);
let argon2Iter = $state(3);
let argon2Mem = $state(65536);

let results: Record<AlgoKey, Result> = $state({
	md5: { hash: "", time: 0, status: "idle" },
	sha1: { hash: "", time: 0, status: "idle" },
	sha256: { hash: "", time: 0, status: "idle" },
	sha512: { hash: "", time: 0, status: "idle" },
	bcrypt: { hash: "", time: 0, status: "idle" },
	argon2: { hash: "", time: 0, status: "idle" },
});

let bcryptToken = 0;
let argon2Token = 0;
let fastToken = 0;

function bytesToHex(bytes: Uint8Array): string {
	return Array.from(bytes)
		.map((b) => b.toString(16).padStart(2, "0"))
		.join("");
}

function hexToBytes(hex: string): Uint8Array {
	const cleaned = hex.replace(/[^0-9a-f]/gi, "");
	const bytes = new Uint8Array(Math.floor(cleaned.length / 2));
	for (let i = 0; i < bytes.length; i++) {
		bytes[i] = Number.parseInt(cleaned.substr(i * 2, 2), 16);
	}
	return bytes;
}

function generateSalt() {
	const bytes = new Uint8Array(16);
	crypto.getRandomValues(bytes);
	salt = bytesToHex(bytes);
}

async function timed<T>(fn: () => Promise<T>): Promise<{ result: T; ms: number }> {
	const start = performance.now();
	const result = await fn();
	return { result, ms: performance.now() - start };
}

async function runFastHashes() {
	const myToken = ++fastToken;
	if (!password) {
		(["md5", "sha1", "sha256", "sha512"] as const).forEach((k) => {
			results[k] = { hash: "", time: 0, status: "idle" };
		});
		return;
	}

	const fns: Record<"md5" | "sha1" | "sha256" | "sha512", (p: string) => Promise<string>> = {
		md5,
		sha1,
		sha256,
		sha512,
	};

	for (const k of Object.keys(fns) as Array<keyof typeof fns>) {
		results[k].status = "computing";
	}

	for (const k of Object.keys(fns) as Array<keyof typeof fns>) {
		const { result, ms } = await timed(() => fns[k](password));
		if (myToken !== fastToken) return;
		results[k] = { hash: result, time: ms, status: "done" };
	}
}

async function runBcrypt() {
	const myToken = ++bcryptToken;
	if (!password || !salt) {
		results.bcrypt = { hash: "", time: 0, status: "idle" };
		return;
	}
	results.bcrypt.status = "computing";

	try {
		const saltBytes = hexToBytes(salt);
		const useSalt = saltBytes.length >= 16 ? saltBytes.slice(0, 16) : (() => {
			const padded = new Uint8Array(16);
			padded.set(saltBytes);
			return padded;
		})();

		const { result, ms } = await timed(() =>
			bcrypt({
				password,
				salt: useSalt,
				costFactor: bcryptCost,
				outputType: "encoded",
			}),
		);
		if (myToken !== bcryptToken) return;
		results.bcrypt = { hash: result, time: ms, status: "done" };
	} catch (e) {
		if (myToken !== bcryptToken) return;
		results.bcrypt = { hash: String(e), time: 0, status: "error" };
	}
}

async function runArgon2() {
	const myToken = ++argon2Token;
	if (!password || !salt) {
		results.argon2 = { hash: "", time: 0, status: "idle" };
		return;
	}
	results.argon2.status = "computing";

	try {
		const saltBytes = hexToBytes(salt);
		const useSalt = saltBytes.length >= 8 ? saltBytes : (() => {
			const padded = new Uint8Array(8);
			padded.set(saltBytes);
			return padded;
		})();

		const { result, ms } = await timed(() =>
			argon2id({
				password,
				salt: useSalt,
				parallelism: 1,
				iterations: argon2Iter,
				memorySize: argon2Mem,
				hashLength: 32,
				outputType: "encoded",
			}),
		);
		if (myToken !== argon2Token) return;
		results.argon2 = { hash: result, time: ms, status: "done" };
	} catch (e) {
		if (myToken !== argon2Token) return;
		results.argon2 = { hash: String(e), time: 0, status: "error" };
	}
}

// 每種觸發各自一個計時器。原本共用一個,載入時最後一個 effect 會把前面的取消掉,
// 導致快速 hash 一開始不會算(要等使用者打字才出現)。
const debounceTimers = new Map<string, ReturnType<typeof setTimeout>>();
function debounced(key: string, fn: () => void, ms = 250) {
	clearTimeout(debounceTimers.get(key));
	debounceTimers.set(key, setTimeout(fn, ms));
}

$effect(() => {
	void password;
	debounced("password", () => {
		runFastHashes();
		runBcrypt();
		runArgon2();
	});
});

$effect(() => {
	void salt;
	debounced("salt", () => {
		runBcrypt();
		runArgon2();
	});
});

$effect(() => {
	void bcryptCost;
	debounced("bcrypt", () => runBcrypt(), 150);
});

$effect(() => {
	void argon2Iter;
	void argon2Mem;
	debounced("argon2", () => runArgon2(), 150);
});

onMount(() => {
	generateSalt();
});

const fastKeys: AlgoKey[] = ["md5", "sha1", "sha256", "sha512"];

function safetyBadge(safety: string): { label: string; cls: string } {
	switch (safety) {
		case "broken":
			return { label: "已破解", cls: "bg-red-500/20 text-red-400" };
		case "fast":
			return { label: "太快不適合密碼", cls: "bg-yellow-500/20 text-yellow-400" };
		case "ok":
			return { label: "可接受", cls: "bg-blue-500/20 text-blue-400" };
		case "best":
			return { label: "2026 推薦", cls: "bg-green-500/20 text-green-400" };
		default:
			return { label: "", cls: "" };
	}
}

const bcryptMeta = algoMeta.bcrypt;
const bcryptBadge = safetyBadge(bcryptMeta.safety);
const argon2Meta = algoMeta.argon2;
const argon2Badge = safetyBadge(argon2Meta.safety);
</script>

<div class="hash-demo flex flex-col gap-6 p-6 card-base">
	<!-- Inputs -->
	<div class="flex flex-col gap-4">
		<label class="flex flex-col gap-1">
			<span class="text-sm font-medium" style="color: var(--text-strong);">輸入密碼(隨便打,不會送出)</span>
			<input
				bind:value={password}
				class="px-3 py-2 rounded-lg bg-[var(--btn-plain-bg)] focus:outline-none focus:ring-2 focus:ring-[var(--primary)]"
				style="color: var(--text-strong);"
				placeholder="hello world"
			/>
		</label>

		<div class="flex gap-2 items-end">
			<label class="flex flex-col gap-1 flex-1">
				<span class="text-sm font-medium" style="color: var(--text-strong);">Salt(hex)</span>
				<input
					bind:value={salt}
					class="px-3 py-2 rounded-lg bg-[var(--btn-plain-bg)] font-mono text-xs focus:outline-none focus:ring-2 focus:ring-[var(--primary)]"
					style="color: var(--text-strong);"
				/>
			</label>
			<button
				onclick={generateSalt}
				class="px-3 py-2 rounded-lg btn-regular hover:bg-[var(--btn-plain-bg-hover)] text-sm whitespace-nowrap"
				style="color: var(--text-strong);"
			>
				🎲 換一個
			</button>
		</div>
	</div>

	<!-- Fast hashes -->
	<div class="flex flex-col gap-2">
		<h3 class="text-base font-semibold" style="color: var(--text-strong);">
			快速 hash <span class="text-xs font-normal" style="color: var(--text-subtle);">(這四個 GPU 每秒能跑數十億次)</span>
		</h3>
		{#each fastKeys as key (key)}
			{@const meta = algoMeta[key]}
			{@const r = results[key]}
			{@const badge = safetyBadge(meta.safety)}
			<div class="flex flex-col gap-1 p-3 rounded-lg bg-[var(--btn-plain-bg)]/50">
				<div class="flex items-center gap-2 flex-wrap">
					<span class="font-mono text-sm font-semibold" style="color: var(--text-strong);">{meta.name}</span>
					<span class="text-xs px-2 py-0.5 rounded {badge.cls}">{badge.label}</span>
					<span class="text-xs ml-auto" style="color: var(--text-subtle);">{meta.year}</span>
				</div>
				<code class="text-xs font-mono break-all leading-relaxed" style="color: var(--text-strong);">
					{r.status === "computing" ? "⏳ 計算中..." : r.hash || "—"}
				</code>
				<div class="flex justify-between text-xs" style="color: var(--text-subtle);">
					<span>{meta.note}</span>
					{#if r.status === "done"}<span>{r.time.toFixed(2)} ms</span>{/if}
				</div>
			</div>
		{/each}
	</div>

	<!-- bcrypt -->
	<div class="flex flex-col gap-2">
		<h3 class="text-base font-semibold" style="color: var(--text-strong);">
			慢 hash(專為密碼設計)
		</h3>

		<div class="flex flex-col gap-2 p-3 rounded-lg bg-[var(--btn-plain-bg)]/50">
			<div class="flex items-center gap-2 flex-wrap">
				<span class="font-mono text-sm font-semibold" style="color: var(--text-strong);">{bcryptMeta.name}</span>
				<span class="text-xs px-2 py-0.5 rounded {bcryptBadge.cls}">{bcryptBadge.label}</span>
				<span class="text-xs ml-auto" style="color: var(--text-subtle);">{bcryptMeta.year}</span>
			</div>
			<label class="flex items-center gap-3 text-xs" style="color: var(--text-subtle);">
				<span class="whitespace-nowrap">cost factor: <strong style="color: var(--text-strong);">{bcryptCost}</strong></span>
				<input
					type="range"
					min="4"
					max="14"
					bind:value={bcryptCost}
					class="flex-1 accent-[var(--primary)]"
				/>
				<span class="whitespace-nowrap">2^{bcryptCost} = {Math.pow(2, bcryptCost).toLocaleString()} 次</span>
			</label>
			<code class="text-xs font-mono break-all leading-relaxed" style="color: var(--text-strong);">
				{results.bcrypt.status === "computing" ? "⏳ 計算中..." : results.bcrypt.hash || "—"}
			</code>
			<div class="flex justify-between text-xs" style="color: var(--text-subtle);">
				<span>{bcryptMeta.note}</span>
				{#if results.bcrypt.status === "done"}<span>{results.bcrypt.time.toFixed(0)} ms</span>{/if}
			</div>
		</div>

		<div class="flex flex-col gap-2 p-3 rounded-lg bg-[var(--btn-plain-bg)]/50">
			<div class="flex items-center gap-2 flex-wrap">
				<span class="font-mono text-sm font-semibold" style="color: var(--text-strong);">{argon2Meta.name}</span>
				<span class="text-xs px-2 py-0.5 rounded {argon2Badge.cls}">{argon2Badge.label}</span>
				<span class="text-xs ml-auto" style="color: var(--text-subtle);">{argon2Meta.year}</span>
			</div>
			<label class="flex items-center gap-3 text-xs" style="color: var(--text-subtle);">
				<span class="whitespace-nowrap w-24">iterations: <strong style="color: var(--text-strong);">{argon2Iter}</strong></span>
				<input
					type="range"
					min="1"
					max="10"
					bind:value={argon2Iter}
					class="flex-1 accent-[var(--primary)]"
				/>
			</label>
			<label class="flex items-center gap-3 text-xs" style="color: var(--text-subtle);">
				<span class="whitespace-nowrap w-24">memory: <strong style="color: var(--text-strong);">{(argon2Mem / 1024).toFixed(0)} MB</strong></span>
				<input
					type="range"
					min="8192"
					max="262144"
					step="8192"
					bind:value={argon2Mem}
					class="flex-1 accent-[var(--primary)]"
				/>
			</label>
			<code class="text-xs font-mono break-all leading-relaxed" style="color: var(--text-strong);">
				{results.argon2.status === "computing" ? "⏳ 計算中..." : results.argon2.hash || "—"}
			</code>
			<div class="flex justify-between text-xs" style="color: var(--text-subtle);">
				<span>{argon2Meta.note}</span>
				{#if results.argon2.status === "done"}<span>{results.argon2.time.toFixed(0)} ms</span>{/if}
			</div>
		</div>
	</div>

	<div class="text-xs leading-relaxed" style="color: var(--text-subtle);">
		💡 <strong>玩看看:</strong>
		(1) 改密碼,觀察前 4 個 hash 多快(通常 1ms 以下);
		(2) bcrypt cost 拉到 12,看時間怎麼變;
		(3) Argon2 memory 拉到 256 MB,瀏覽器會卡一下 — 這就是「攻擊者也會卡」的設計;
		(4) 換 salt,所有 hash 結果跟著變 — 同密碼不同 salt = 不同 hash。
	</div>
</div>
