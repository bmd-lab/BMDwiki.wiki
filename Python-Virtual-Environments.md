# 🐍 Python Virtual Environments

This guide will help you set up a Python Virtual Environment (PVE) on both:

- 💻 **Your Mac**
- ⚙️ **The POWER cluster**

By the end, you'll have an isolated and clean Python environment running smoothly on both machines. 🎯

---

## 🍎 PVE on Your Mac

First, open your Terminal and install **Homebrew**, a package manager that makes software installation easy:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

👀 You'll be prompted to add some lines to your shell's `PATH`. Follow the on-screen instructions.

---

### 🍺 Install GCC (includes gfortran)

This will be useful later, especially for scientific Python packages:

```bash
brew install gcc
```

---

### 🐍 Install Micromamba

Micromamba is a fast and lightweight package and environment manager. Install it via Homebrew:

```bash
brew install micromamba
```

Once installed, you'll again be prompted to add Micromamba to your shell:

```bash
/opt/homebrew/opt/micromamba/bin/micromamba shell init -s zsh -p ~/micromamba
```

---

### 🧙‍♂️ Make Your Life Easier with an Alias

To simplify usage, alias `mamba` to `micromamba`:

1. Open your zprofile file:

    ```bash
    vim ~/.zprofile
    ```

2. Add this line to the bottom:

    ```bash
    alias mamba="micromamba"
    ```

💡 Now you can use `mamba` commands on both your Mac **and** the POWER cluster with the same syntax!

---

## ⚡ PVE on POWER

Let’s configure your virtual environment on the POWER cluster. 💪

### 🧾 Modify `.bashrc`

Add this line to the end of your `.bashrc` file:

```bash
module load mamba > /dev/null
```

Then apply the change:

```bash
source ~/.bashrc
```

✅ You’re now ready to create environments with Mamba on POWER!

---

## 🏗️ Creating a Virtual Python Environment

Run the following command (replace `<youraccountname>` with your username):

```bash
mamba create --prefix /leeburton-data/<youraccountname>/envs/my_env python=3.8
```

🎯 It’s **important** to use Python 3.8 — later tools like **USPEX** depend on it.

---

### 🚀 Activate the Environment

```bash
mamba activate /bmd/<youraccountname>/envs/my_env
```

You'll now see the environment name in your terminal prompt. 🟢

---

### 📦 Install Required Packages

Inside the environment, install these useful Python modules:

```bash
mamba install spglib
mamba install ase
mamba install numpy
mamba install scipy
```

Each module plays a role in atomic simulations and numerical operations.

---

### 📴 Deactivate the Environment

When you're done:

```bash
mamba deactivate
```

🔁 You can reactivate the same environment anytime using the `mamba activate` command again.

---

## 🎉 All Set!

You now have working Python virtual environments on both your **Mac** 🍏 and the **POWER cluster** ⚙️. Enjoy clean and reproducible scientific computing!

➡️ Move on to [Tutorial 10](https://github.com/bmd-lab/tutorials/wiki/Using-Python) for the next step in your journey! 🚀
