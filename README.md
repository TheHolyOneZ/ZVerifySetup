# ZVerifySetup
An automated Discord server setup tool specifically designed for verification bot systems. This extension streamlines the process of configuring channel permissions, roles, and access controls to create a secure verification environment for your Discord server.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# ZVerifySetup

## Description
An automated Discord server setup tool specifically designed for verification bot systems. This extension streamlines the process of configuring channel permissions, roles, and access controls to create a secure verification environment for your Discord server.

## Features

### 🔐 Fully Automated Permission Setup
- **EXPLICITLY** sets verified role permissions on ALL channels
- **REMOVES** non-admin role permissions for complete clean setup
- **@everyone ONLY sees public channels** (read-only, never verification)
- **Autorole ONLY sees verification + public channels** (read-only)
- **Verified role sees member channels** (read/write) but NOT verification
- **PROTECTS** admin channels from all non-admin access
- **AUTOMATES** complete permission management with intelligent role cleanup

### 🤖 Autorole System Support
- Compatible with servers that use autorole systems
- Configures verification channel visibility based on autorole setup
- Supports both traditional @everyone and autorole-based verification

### 🌐 Flexible Channel Configuration
- **Verification Channel**: Where users complete verification (ONLY autorole can see)
- **Public Channels**: Channels visible to @everyone (read-only for all roles)
- **Admin Channels**: Admin-only access channels (completely hidden from others)
- **Member Channels**: Verified-user-only channels (verified role can read/write)

### ✏️ Advanced Write Permissions
- Granular control over which roles can write in specific channels
- **Include mode**: Role can write ONLY in selected channels
- **Exclude mode**: Role can write everywhere EXCEPT selected channels
- Preserves existing read permissions while managing write access
- Perfect for preventing messages in announcement or rules channels

### 📊 Setup Management
- Review configuration before applying changes
- Status checking for current setup
- Reset functionality for starting over

## Available Commands

### Main Setup Command
- `?zverify_setup` / `?zvsetup` / `?zverifysetup`
  - **Permission Required**: Administrator
  - **Description**: Start the interactive verification setup process

### Management Commands
- `?zverify_status` / `?zvstatus`
  - **Permission Required**: Administrator  
  - **Description**: Check current verification setup status

- `?zverify_reset` / `?zvreset`
  - **Permission Required**: Administrator
  - **Description**: Reset verification setup for the server

## How It Works

1. **Select Verification Channel** - Choose where users verify
2. **Configure Autorole** (if applicable) - Set up autorole system
3. **Choose Verified Role** - Role given after verification
4. **Select Public Channels** (optional) - Channels visible to @everyone
5. **Select Admin Channels** (optional) - Admin-only channels
6. **Configure Write Permissions** (optional) - Control message permissions
7. **Review & Apply** - Confirm and apply the setup

## Permission Structure

After setup completion:

### 🔐 Verification Channel
- ✅ **Autorole**: Can see (read-only) - for verification process
- ❌ **@everyone**: Cannot see
- ❌ **Verified role**: Cannot see (they're already verified!)

### 🌐 Public Channels  
- ✅ **@everyone**: Can see (read-only)
- ✅ **Autorole**: Can see (read-only)
- ✅ **Verified role**: Can see (read-only)
- ⚙️ **Write permissions**: Applied based on your configuration

### 🔐 Member Channels
- ❌ **@everyone**: Cannot see
- ❌ **Autorole**: Cannot see (must verify first)
- ✅ **Verified role**: Can see and write
- ⚙️ **Write permissions**: Applied based on your configuration

### 🔒 Admin Channels
- ❌ **@everyone**: Cannot see
- ❌ **Autorole**: Cannot see
- ❌ **Verified role**: Cannot see
- ✅ **Admin roles**: Can see and write (automatic detection)

## Security Features

- **Complete role permission cleanup** - removes all non-admin role permissions
- **Explicit permission assignment** - no inheritance confusion
- **Admin role auto-detection** - preserves administrator/manage_channels roles
- **Comprehensive permission validation** - validates all roles and channels
- **Detailed logging** - full audit trail of all permission changes
- **Safe application** with confirmation prompts
- **Write permission preservation** - keeps read permissions when modifying write access

---

*Made By TheHolyOneZ*
