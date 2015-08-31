The PowerShell execution policy must be set to anything other than the default setting of 'Restricted', as this setting does not allow scripts to run. The files within this module are digitally signed and will run whether the policy is set to 'Unrestricted', 'RemoteSigned' or 'AllSigned'. To do this, right click on PowerShell and select 'Run as Administrator'. Then:

  `PS C:> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
