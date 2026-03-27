import os
import time
import subprocess

# ----------------------------------------
# Utility: Clear screen
# ----------------------------------------
def clear():
    os.system("clear")


# ----------------------------------------
# Create Zombie Process
# ----------------------------------------
def create_zombie():
    pid = os.fork()

    if pid > 0:
        # Parent does NOT wait immediately
        return pid
    else:
        # Child exits → becomes zombie
        os._exit(0)


# ----------------------------------------
# Create Orphan Process
# ----------------------------------------
def create_orphan():
    pid = os.fork()

    if pid > 0:
        # Parent exits → child becomes orphan
        os._exit(0)
    else:
        # Child continues running
        time.sleep(2)
        return os.getpid()


# ----------------------------------------
# Get Process Info
# ----------------------------------------
def get_process_info(pid):
    try:
        output = subprocess.check_output(
            ["ps", "-o", "pid,ppid,state,cmd", "-p", str(pid)],
            text=True
        )
        return output.strip()
    except:
        return f"Process {pid} not found"


# ----------------------------------------
# Monitor Function
# ----------------------------------------
def monitor(zombie_pid, orphan_pid):
    for i in range(10):
        clear()
        print("🖥️ PROCESS MONITOR DASHBOARD\n")

        print("🧟 Zombie Process:")
        print(get_process_info(zombie_pid))

        print("\n👶 Orphan Process:")
        print(get_process_info(orphan_pid))

        print("\nStates: Z = Zombie | S = Sleeping")
        print("Refreshing...\n")

        time.sleep(2)


# ----------------------------------------
# MAIN
# ----------------------------------------
def main():
    print("Starting Project...\n")

    # Step 1: Create Zombie
    zombie_pid = create_zombie()
    print("Zombie PID:", zombie_pid)

    time.sleep(2)

    # Step 2: Create Orphan (in separate fork)
    pid = os.fork()

    if pid > 0:
        # Parent continues monitoring
        orphan_pid = pid
        monitor(zombie_pid, orphan_pid)

        # Clean zombie at end
        os.wait()
        print("\nZombie cleaned. Project Ended.")

    else:
        # Child becomes orphan
        os._exit(0)


if __name__ == "__main__":
    main()
