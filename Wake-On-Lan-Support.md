The **VPin Studio Launcher** provides a Wake-on-LAN (WOL) functionality using a Magic Packet to power on any VPin Studio Servers that are in sleep mode.

## Configuring WOL in the Launcher

Each saved connection in the [Connection Manager](https://github.com/syd711/vpin-studio/wiki/Connection-Manager) can
store the MAC address and magic packet port of the cabinet it points to. If the Launcher detects that a saved
connection is unreachable and may just be asleep, a Wake-on-LAN button appears next to it - clicking it sends the
magic packet and re-checks the connection. This requires WOL to be enabled and configured on the target cabinet
itself, as described below.

You don't have to enter the MAC address yourself: the VPin Studio Server reports the MAC address of its network
adapter, and the Studio stores it with the connection while it is connected to the cabinet. Connect to the cabinet
once while it is awake. As the address no longer has to be looked up in the local network, it is also known on macOS
and for cabinets in another subnet (the magic packet is sent as broadcast, so your network still has to deliver it to
the cabinet). A woken cabinet is shown as online as soon as its server has started.

## Enabling WOL On The Cabinet

To enable WOL on the cabinet so it can be woken up, follow these steps:
  1. **Enable Wake-on-LAN in BIOS**:
     - Restart your computer and enter the BIOS/UEFI settings (typically by pressing **DEL** or **F2** during boot).
     - Navigate to the **Advanced Settings** or **Power Management** section.
     - Enable the **Wake-on-LAN** or **WOL** option.
     - Save and exit the BIOS.
     - **Note**: The exact location and name of the WOL setting may vary by motherboard manufacturer. Refer to your motherboard's user manual or the manufacturer's website for specific instructions.
  2. **Configure Wake-on-LAN in Windows**:
     - Open **Device Manager**, find your network adapter, and go to its **Properties**.
     - In the **Power Management** tab:
       - Enable **Allow this device to wake the computer**.
       - Enable **Only allow a magic packet to wake the computer**.
     - In the **Advanced** tab, enable **Wake-on-LAN** and related options (e.g., **Wake on Magic Packet**).
  3. **Adjust Power Settings**:
     - Open **Control Panel > Hardware and Sound > Power Options**.
     - Under your active power plan, go to **Change plan settings > Change advanced power settings**.
     - Expand **Sleep > Allow wake timers** and enable it.

**Important Note**: Enabling Wake-on-LAN can cause the computer to wake up from sleep due to any network activity. To prevent unintended wake-ups, ensure that the **Only allow a magic packet to wake the computer** option is set in the network adapter's settings.

This allows users to remotely wake VPin Studio Servers even if they are in sleep mode while avoiding unintended power-on events.