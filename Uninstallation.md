These steps will delete Fail2Ban4Win and the firewall rules it created from a computer.

1. Stop the service using, for example, PowerShell (elevated).
    ```ps1
    Stop-Service Fail2Ban4Win
    ```
1. Remove any remaining firewall rules using either one of the following two techniques.
    - Using the Windows Defender Firewall GUI
        1. Open Windows Defender Firewall with Advanced Security (`wf.msc`).
        1. Go to Inbound Rules.
        1. Filter by Group › Fail2Ban4Win.
            - If Fail2Ban4Win doesn't appear in Filter by Group, skip to Step 3.
        1. Delete all the rules that appear in this filtered list.
    - Using Fail2Ban4Win
        1. Set `unbanAllOnStartup` to `true` in `configuration.json`.
        1. Start the service briefly, which deletes the rules asynchronously at startup.
            ```ps1
            Start-Service Fail2Ban4Win; Start-Sleep -Seconds 5; Stop-Service Fail2Ban4Win
            ```
1. Delete the service.
    ```ps1
    Remove-Service Fail2Ban4Win
    ```
1. Delete the installation directory, for example, `C:\Program Files\Fail2Ban4Win\`.