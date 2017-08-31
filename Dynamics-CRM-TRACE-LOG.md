手順.TXT
CRM-APサーバ全台で実施します。

1. 「MSCRM_Trace_Start.reg」をダブルクリックします。 
　　レジストリエディターの確認メッセージで「はい」をクリックします。 
2. 下記のコマンドを入力し、[OK] をクリックします。 
     regedit 
3. レジストリ エディタが開きますので、左側から下記のフォルダを開きます。 
     HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSCRM 
4.  次のエントリを確認します。 
    TraceEnabled（DWORD）値 : 1 
    TraceCategories（文字列）値 : *:Verbose 
    TraceCallStack（DWORD）値：1 
    TraceRefresh（DWORD）値 : 0~99の数値 ※ 値を変更することが重要です。 
5. トレース ログが次のフォルダに出力されます。 
    C:\Program Files\Microsoft Dynamics CRM\Trace 
      ※出力が開始されない場合は、ステップdの TraceRefresh 値を別の値に変更します。 


6. 事象を再現します。 


7. 事象の再現が終了したら、「MSCRM_Trace_STOP.reg」をダブルクリックします。 
　　レジストリエディターの確認メッセージで「はい」をクリックします。 
8. 下記のコマンドを入力し、[OK] をクリックします。 
     regedit 
9. レジストリの次の値を確認します。 
    TraceEnabled（DWORD）値 : 0 
    TraceRefresh（DWORD）値 : 0 ~ 99の数値 ※ ステップ 4 で指定した値から別の値に変更することが重要です。 

MSCRM_Trace_Start.reg

Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSCRM]
"TraceEnabled"=dword:00000001
"TraceCategories"="*:Verbose"
"TraceCallStack"=dword:00000001
"TraceRefresh"=dword:00000001

MSCRM_Trace_STOP.reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSCRM]
"TraceEnabled"=dword:00000000
"TraceRefresh"=dword:00000000
