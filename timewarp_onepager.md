# ⚡ TIMEWARP ⚡
### *Let's do the time warp again!*
**Git time travel for developers**

---

## The Problem

Ever had to debug "it worked last week"? Spent hours recreating old development environments? Struggled with:

- **Dependency hell**: Different `package.json` versions, missing packages, broken builds
- **Database schema conflicts**: Your code expects v10 schema but you're on v15
- **Environment mismatches**: Wrong configs, missing env vars, different tool versions
- **Time-consuming context switching**: 30+ minutes to safely checkout old commits

**Git tracks your code, but not your complete development environment.**

## The Solution

`timewarp` extends git with **instant, complete environment time travel**.

```bash
$ git log --oneline -5
abc123f (HEAD) Add new feature X
def456a Fix critical bug Y  
ghi789b Refactor database layer
jkl012c Initial implementation

$ timewarp ghi789b
🌀 Warping to ghi789b (Refactor database layer)...
📦 Dependencies restored (node_modules cached)
🗄️ Database rolled back 2 migrations  
⚙️ Environment variables updated
✅ Warped to March 15, 2023 (2 months ago)

$ npm test
✅ All tests passing (exactly as they were then)

$ timewarp return
🔄 Back to present in 0.5 seconds
```

## Key Features

### 🚀 **Instant Time Travel**
- Jump to any commit, branch, tag, or date
- Complete environment restoration in seconds
- Pre-cached dependency states for speed

### 📦 **Smart Dependency Management** 
- Automatic `node_modules`, `venv`, `target/` restoration
- Handles version conflicts intelligently
- Supports Node.js, Python, Rust, Go, and more

### 🗄️ **Database Time Travel**
- Automatic schema migration handling
- Safe rollback with data protection
- Multiple database support (PostgreSQL, MySQL, SQLite)

### ⚙️ **Environment Consistency**
- Config files, environment variables, tool versions
- Working directory state preservation
- Cross-platform support (Linux, macOS, Windows)

## How It Works

### Three Operation Modes

**🎯 Manual Mode** - Zero background processes
- On-demand environment resolution
- Perfect for occasional use
- No daemon, complete user control

**🚀 Daemon Mode** - Always-ready time travel  
- Background preparation of common targets
- Instant warps to recent commits
- Automatic environment tracking

**🔄 Hybrid Mode** - Best of both worlds
- Daemon starts/stops based on activity
- Efficient when idle, fast when needed

### Smart Caching System

```
.timewarp/
├── snapshots/           # Environment states
├── dependencies/        # Cached package installations  
│   ├── node_7a3f9b2c/  # Specific dependency trees
│   └── python_9d4e1a5f/
├── schemas/            # Database snapshots
└── config.toml         # Project preferences
```

## Getting Started

```bash
# Install
$ cargo install timewarp

# Initialize in your project
$ cd my-project
$ timewarp init
🔍 Analyzing project... (Node.js + PostgreSQL detected)
⚙️ Choose operation mode: [1] Manual [2] Daemon [3] Hybrid
📸 Creating baseline snapshot...
✅ timewarp ready!

# Time travel
$ timewarp v1.2.0      # Warp to version tag
$ timewarp HEAD~10     # Go back 10 commits  
$ timewarp yesterday   # Time-based warp
$ timewarp return      # Back to present
```

## Use Cases

### 🐛 **Bug Investigation**
"When did this break?" → `timewarp --bisect`

### 🔄 **Environment Debugging** 
"It works in prod but not dev" → `timewarp production-tag`

### 📊 **Performance Comparison**
"Was it faster before?" → `timewarp v1.0.0` → run benchmarks

### 🧪 **Safe Experimentation**
Try risky changes → `timewarp return` if things break

### 📚 **Code Archaeology**
Understand system evolution → explore any historical state

## Technical Highlights

- **Language**: Rust (performance + safety)
- **Git Integration**: Extends git workflow naturally  
- **Caching Strategy**: Intelligent deduplication and compression
- **Safety**: Automatic backups, rollback protection
- **Extensibility**: Plugin system for custom environments

## Competitive Advantage

| Tool | Scope | Speed | Safety | Ease |
|------|-------|-------|--------|------|
| `git checkout` | Code only | Fast | Risky | Hard |
| Docker | Full environment | Slow | Safe | Complex |
| VM snapshots | Full system | Very slow | Safe | Very complex |  
| **timewarp** | **Dev environment** | **Very fast** | **Safe** | **Easy** |

## Target Market

- **Full-stack developers** (complex environment dependencies)
- **DevOps engineers** (multiple environment management)
- **Open source maintainers** (supporting multiple versions)
- **Enterprise teams** (legacy system maintenance)
- **CS educators** (demonstrating code evolution)

## Roadmap

- **v0.1**: Core time travel (Node.js, Python, basic databases)
- **v0.2**: Advanced caching, more languages (Rust, Go, Java)
- **v0.3**: Team collaboration features, shared snapshots
- **v0.4**: IDE integration (VS Code, IntelliJ plugins)
- **v1.0**: Enterprise features, advanced database handling

---

### ⚡ *"Just a jump to the left, and a step to the right"* ⚡

**timewarp** transforms git from a code versioning tool into a **complete development time machine**.

**Try it today**: `cargo install timewarp`

**Learn more**: [github.com/timewarp-dev/timewarp](https://github.com/timewarp-dev/timewarp) • **License**: MIT