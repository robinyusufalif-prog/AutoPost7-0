# AutoPost7-0
AutoPost 7.0 - Social Media Automation Platform 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#17152b">
<title>AutoPost 7.0</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f4f3fa;color:#211d35;font-family:Arial,sans-serif}
header{background:#211936;color:white;padding:22px}
header h1{margin:0;font-size:25px}
header p{color:#c9c1df;margin:7px 0 0}
main{max-width:650px;margin:25px auto;padding:16px}
.card{background:white;border-radius:16px;padding:20px;margin-bottom:17px;box-shadow:0 3px 15px #21193612}
h2{margin-top:0}
input,textarea,button{width:100%;padding:13px;margin:7px 0;border-radius:9px;font-size:15px}
input,textarea{border:1px solid #ddd9e8}
textarea{min-height:110px;resize:vertical}
button{border:0;background:#704be8;color:white;font-weight:bold;cursor:pointer}
button.secondary{background:#eae5fa;color:#39266f}
button.danger{background:#b93850;width:auto;padding:8px 13px}
.small{color:#777;font-size:13px}
.hidden{display:none}
.post{border-top:1px solid #eee;padding:12px 0}
.post p{white-space:pre-wrap;overflow-wrap:anywhere}
#message{padding:10px;border-radius:8px;margin-bottom:12px}
</style>
</head>
<body>
<header>
<h1>⚡ AutoPost 7.0</h1>
<p>Your Social Media Creator Studio</p>
</header>

<main>
<div id="message" class="hidden"></div>

<section id="auth" class="card">
<h2>Welcome, Creator!</h2>
<p class="small">Sign in or create your free account.</p>
<form id="authForm">
<input id="email" type="email" placeholder="Email address" required>
<input id="password" type="password" placeholder="Password (minimum 6 characters)" minlength="6" required>
<button id="authButton" type="submit">Login</button>
</form>
<button class="secondary" id="toggleAuth" type="button">Create a new account</button>
</section>

<section id="dashboard" class="hidden">
<div class="card">
<h2 id="welcome">Creator Dashboard</h2>
<p class="small">Your plan: Free</p>
<button class="secondary" id="logout">Log out</button>
</div>

<div class="card">
<h2>Create a post</h2>
<form id="postForm">
<input id="title" placeholder="Post title" required>
<textarea id="content" placeholder="Write your post content..." required></textarea>
<select id="platform" style="width:100%;padding:13px;border:1px solid #ddd9e8;border-radius:9px;margin:7px 0">
<option value="Facebook">Facebook</option>
<option value="Instagram">Instagram</option>
<option value="TikTok">TikTok</option>
<option value="YouTube">YouTube</option>
</select>
<button type="submit">Save Draft</button>
</form>
</div>

<div class="card">
<h2>My saved drafts</h2>
<div id="drafts"><p class="small">Loading drafts...</p></div>
</div>
</section>
</main>

<script>
const SUPABASE_URL = "https://wdwqkguuzjeyhmhbamep.supabase.co";
const SUPABASE_KEY = "PASTE_YOUR_PUBLIC_PUBLISHABLE_OR_ANON_KEY_HERE";

const client = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_KEY
);

let registering = false;
let currentUser = null;

const $ = id => document.getElementById(id);

function message(text, error=false) {
  $("message").textContent = text;
  $("message").style.background = error ? "#ffe5e5" : "#e4f8e9";
  $("message").style.color = error ? "#a11" : "#17652a";
  $("message").classList.remove("hidden");
}

function showScreen(loggedIn) {
  $("auth").classList.toggle("hidden", loggedIn);
  $("dashboard").classList.toggle("hidden", !loggedIn);
}

$("toggleAuth").addEventListener("click", () => {
  registering = !registering;
  $("authButton").textContent = registering ? "Create Account" : "Login";
  $("toggleAuth").textContent = registering
    ? "Already have an account? Login"
    : "Create a new account";
});

$("authForm").addEventListener("submit", async event => {
  event.preventDefault();
  const email = $("email").value.trim();
  const password = $("password").value;

  $("authButton").disabled = true;

  try {
    if (registering) {
      const {data, error} = await client.auth.signUp({
        email, password
      });
      if (error) throw error;

      if (data.session) {
        message("Account created successfully!");
      } else {
        message("Account created. Check your email to confirm, then log in.");
      }
    } else {
      const {error} = await client.auth.signInWithPassword({
        email, password
      });
      if (error) throw error;
      message("Login successful!");
    }
  } catch (error) {
    message(error.message, true);
  } finally {
    $("authButton").disabled = false;
  }
});

async function loadDrafts() {
  if (!currentUser) return;

  $("drafts").textContent = "Loading...";

  const {data, error} = await client
    .from("drafts")
    .select("*")
    .eq("user_id", currentUser.id)
    .order("created_at", {ascending:false});

  if (error) {
    $("drafts").textContent = error.message;
    return;
  }

  $("drafts").replaceChildren();

  if (!data.length) {
    $("drafts").textContent = "No drafts yet. Create your first post!";
    return;
  }

  data.forEach(draft => {
    const item = document.createElement("div");
    item.className = "post";

    const heading = document.createElement("h3");
    heading.textContent = draft.title || "Untitled";

    const details = document.createElement("p");
    details.textContent = draft.content || "";

    const platform = document.createElement("p");
    platform.className = "small";
    platform.textContent = draft.platform || "No platform";

    const remove = document.createElement("button");
    remove.className = "danger";
    remove.textContent = "Delete";
    remove.addEventListener("click", async () => {
      if (!confirm("Delete this draft?")) return;
      const {error} = await client
        .from("drafts")
        .delete()
        .eq("id", draft.id);
      if (error) message(error.message, true);
      else {
        message("Draft deleted.");
        loadDrafts();
      }
    });

    item.append(heading, details, platform, remove);
    $("drafts").append(item);
  });
}

$("postForm").addEventListener("submit", async event => {
  event.preventDefault();
  if (!currentUser) return;

  const button = event.submitter;
  button.disabled = true;

  const {error} = await client.from("drafts").insert({
    user_id: currentUser.id,
    title: $("title").value.trim(),
    content: $("content").value.trim(),
    platform: $("platform").value,
    status: "draft"
  });

  button.disabled = false;

  if (error) {
    message(error.message, true);
    return;
  }

  $("postForm").reset();
  message("Your draft was saved successfully!");
  loadDrafts();
});

$("logout").addEventListener("click", async () => {
  const {error} = await client.auth.signOut();
  if (error) message(error.message, true);
});

async function updateApp(session) {
  currentUser = session?.user || null;
  showScreen(!!currentUser);

  if (currentUser) {
    $("welcome").textContent =
      "Welcome, " + (currentUser.email || "Creator") + "!";
    await loadDrafts();
  }
}

client.auth.onAuthStateChange((_event, session) => {
  updateApp(session);
});

client.auth.getSession().then(({data, error}) => {
  if (error) message(error.message, true);
  updateApp(data.session);
});
</script>
</body>
</html>
