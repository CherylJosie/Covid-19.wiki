Welcome to the Covid-19 wiki! This spreadsheet processes, graphs, and models the Johns Hopkins Covid-19 world time series. Importing updated data is simple and many revealing graphs are generated.

The .ods spreadsheet auto-fills unexpected decreasing time series data in confirmed, deaths, recovered with a copy of the previous value (i.e. decreasing value is assumed goof) and plots the data on a chart as expected.

No manual adjustment of the plot data range is required after importing the latest data. The imported data is processed and copied onto a second set of sheets and the end of the time series is also auto-filled with a copy of the last/greatest date or datum through to the end of the initialized/plotted cell (chart data) range. The XY plot overlays all the remaining 'empty' cells of the range onto the same chart location as the last valid/imported data point in the Johns Hopkins time series. All plots still look OK, and only minor adjustments of the plot axes formatting may be optionally preferred to zoom in on the dates or ranges of interest.

![](https://cvws.icloud-content.com/B/AXpRYQdEydq7o2iHmF7bG5SCMO4xAY5S6iNMZ09uxdweH8MBayF1Y5E4/2020-04-08-raw-world-.png?o=Ao8f37o91cHszqlAFSPExn9P2-l1SlMdIIU3mY5cwMRF&v=1&x=3&a=CAogjPHeEfuZDYAtbWJjX7f65-Y3QWxkXjMsfnudJZHb-EASHRDA5_LwlS4Y4N6p8ZUuIgEAUgSCMO4xWgR1Y5E4&e=1586422771&k=a_6fUsjOzg1OBfe0LGgcTg&fl=&r=12efd355-4d96-4381-9fe2-e4d53ebf8002-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=pHmqxEpDzu0ruA5EBvj5ZixN9CY&cd=i)

All three raw series are plotted together for a sanity check on the integrity of the import.

![](https://cvws.icloud-content.com/B/ARwVdydg11bgWfnRfNMcmlXmCe6OAeP78rvqySkqg-3z3fmiQ0JC3AzS/2020-04-08-processed-world-.png?o=Ah244oRyDGmeJci_AZIxZFVOQGfQr7jmVfRW6qvkBee2&v=1&x=3&a=CAogmg4uvdHpqjmF60mY3vkFsqiRLussRaYKcUDTbl07CBsSHRCHt7rwlS4Yp67x8JUuIgEAUgTmCe6OWgRC3AzS&e=1586421847&k=aZwnPnxtJkKZ_brCEaxEBg&fl=&r=edf463b3-a753-48bd-98b4-d9ee87d8f7e4-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=Zx6cJ-4pWX_mIOex00wuHx42Wt4&cd=i)

A daily differentiation series is also plotted to detect short-term trends.

In addition to plots of the confirmed, deaths, and recovered data from Johns Hopkins, the .ods spreadsheet generates processed plots from the Johns Hopkins database that look like this:

![](https://cvws.icloud-content.com/B/ARXuxLMjdtH58_7HK1T1ZX9TSVXDAWAA_bqW_ycurAVw9N9S54o_k3em/2020-04-08-deaths-per-100k-world.png?o=AhB3VyrgY5AWE8IYyaWLABhyB4fepwBH7OfNeE5Y-5VX&v=1&x=3&a=CAogZyrfaLkqRdJSPGAIVFWGJ5mPfoa-ZpE2iAgY9tRDvmQSHRCvhefulS4Yz_yd75UuIgEAUgRTSVXDWgQ_k3em&e=1586418384&k=RYKZSxO5KXUuEK666IJPgg&fl=&r=44d1e3d7-12c3-4535-9504-60b198680244-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=J1C4tZiGwAdbhgFHQboTYu19yyY&cd=i)
The world plots include a Gaussian model that is visually fit by the user to the deaths data. The /100K is calculated from the Wikipedia estimate of world population.

![](https://cvws.icloud-content.com/B/AbvX0FpOw8VNCFHFvvUQuUlnN58yAXXcT7MatN7SZcLFzJhjo_z6ZGxR/2020-04-08-percent-world.png?o=AtyuxEnLvdpu1ftGtxDn_hNrranDuyIfGLB-iB9TXuIA&v=1&x=3&a=CAogsDA4pEY-_YGcHaST36X7R1o9iIQnAujbT6HsP4cYQ4MSHRCC59HvlS4Yot6I8JUuIgEAUgRnN58yWgT6ZGxR&e=1586420133&k=AtXNc951u5_il-B7ih7rOQ&fl=&r=c07f5c5f-e044-4e2b-be83-2d70dc8818ba-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=BmFRstB53mGzBGFy8AAsPl8oFCs&cd=i)
Two separate metrics are included for the death rate: %/resolved and %/confirmed.

![](https://cvws.icloud-content.com/B/AQSAvuTqTtTiXS2G_tDVDq0vPD2wAYTQFLxJPsmpgEyA65PZohH5WAGX/2020-04-08-percent-world-2.png?o=ApzcadwZxqZG3Jazr6YLgBYIen-9weiENYgFqYVXMbRK&v=1&x=3&a=CAoggjOQe7R6CmcaT0xctswi8IH0f3BAksqUVQRbMGuyRG8SHRCmxezvlS4Yxryj8JUuIgEAUgQvPD2wWgT5WAGX&e=1586420571&k=imROo7O0q_CdSsbxEh5c5Q&fl=&r=9e7d1ddb-536f-46ef-839b-1ec80e1cd08b-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=ZueDzP5i0H7J8VLJo43KxSdLh6g&cd=i)
If the resolved cases data is not trusted, the %/resolved can be suppressed.

![](https://cvws.icloud-content.com/B/AcAkRRClGE0mdYhVUHmZdbIGj9_nAVpubVheamHUUa15oTZxYaKE5xBj/2020-04-08-deaths-per-100k-italy.png?o=Ai7b2hhKCPj1OA1vUlih2gfzzeN6Z59x2YIcySljkfDi&v=1&x=3&a=CAogGvc5YhegGd1qUUPs13q62a4dnV8L8jim03A_mKq8aboSHRDTrYvvlS4Y86TC75UuIgEAUgQGj9_nWgSE5xBj&e=1586418979&k=xxPXTogt_-5uoiChRMzkwA&fl=&r=c39a3aa2-fe9e-4124-bbf6-ed8b1c5068a4-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=7DtcjCSri7aPOH4ePNBL_2uY9cw&cd=i)

The database can be filtered and plotted by nation.

![](https://cvws.icloud-content.com/B/AXSPxvkm1H925-Lcs8q2YFhC5qqkAf6uqhxYg386dwPCKZKCK6f2A34A/2020-04-07-new-per-100k-spain-us.png?o=Alec4fiM_uQLIahKGcwGRU8LNe3jNyJ1Zpe32sK3qaWM&v=1&x=3&a=CAogfuQADsqPkYsNKtt7M_hQLcGqyH1b2E0W-2NVO7WyX_gSHRCIr6PvlS4YqKba75UuIgEAUgRC5qqkWgT2A34A&e=1586419372&k=XLdgHymmj8MbCP39zxSscw&fl=&r=4f0f6f2d-f66d-4d06-8c9e-560c869707ec-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=vSSileo1_Fyo9XWz0TJr9VSoX-8&cd=i)

Two nations can be compared side-by-side.

![](https://cvws.icloud-content.com/B/AQSAvuTqTtTiXS2G_tDVDq0vPD2wAYTQFLxJPsmpgEyA65PZohH5WAGX/2020-04-08-percent-world-2.png?o=ApzcadwZxqZG3Jazr6YLgBYIen-9weiENYgFqYVXMbRK&v=1&x=3&a=CAoggjOQe7R6CmcaT0xctswi8IH0f3BAksqUVQRbMGuyRG8SHRCmxezvlS4Yxryj8JUuIgEAUgQvPD2wWgT5WAGX&e=1586420571&k=imROo7O0q_CdSsbxEh5c5Q&fl=&r=9e7d1ddb-536f-46ef-839b-1ec80e1cd08b-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=ZueDzP5i0H7J8VLJo43KxSdLh6g&cd=i)

The two nations can be separated by a time shift for clarity. The model peak still reports the actual timing.

![](https://cvws.icloud-content.com/B/AQegMOWrGBBqiGx6JPaHR5qRTVn_AatLI0-oEU8BLgVCmNJ3eOF9gTAT/2020-04-07-km-per-actuve-spain-us.png?o=Ahdyx1wV-q_X0n3B6-j4JbmMnQLATutYdftOkNznljkZ&v=1&x=3&a=CAogLz7eKtcON5tTgBnTM0GFwOiePc0KVoWEpJS2l6nKXiMSHRD_rqPvlS4Yn6ba75UuIgEAUgSRTVn_WgR9gTAT&e=1586419372&k=ih5YOOFfWAzKIgG-aAKbNQ&fl=&r=4f0f6f2d-f66d-4d06-8c9e-560c869707ec-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=tL4Z3OSYKokEF2d2TtOWIHmDTcQ&cd=i)

The proximity between nearest neighbors

![](https://cvws.icloud-content.com/B/AV_vplnzY1kK4B8e49G0TXoV-6jvAeP1NTiddtdwAmOidz7TKuEgPW_8/2020-04-07-deaths-per-100k-spain-us.png?o=Ar1dmErB_RAuXfuSIVGZe_1P-qqckVE9_sohnOmsGzEY&v=1&x=3&a=CAog5Wt30f5ns8r6Ut1tAhGUeww5iXW4nfsUsGjIPttS0LkSHRCRhKPvlS4YsfvZ75UuIgEAUgQV-6jvWgQgPW_8&e=1586419367&k=Mq2L3IPPEFyqoMjRhXlgNQ&fl=&r=fc98ce16-c628-4fd7-b57f-33eb4b515df1-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=iiOK_osobPQjEsFPoVAV8nEEwWc&cd=i)

![](https://cvws.icloud-content.com/B/AWqRnm-9Lpqz8Cn9tYtgjpzGttCUAXzp4xTClrGm51w0F0Yb5aO3Be2j/2020-04-07-deaths-per-100k-italy-us-imperial.png?o=Ai-oClHajX6U4ZJIvN1THpQpBMRzQREa_77u_AUMdJhd&v=1&x=3&a=CAogHiVB3CjPRM-n7OstgDZnGnEqKatIEdphAqsaJvk7jEoSHRCw96LvlS4Y0O7Z75UuIgEAUgTGttCUWgS3Be2j&e=1586419365&k=bCJLmD9sEuNZUy40q1pWBA&fl=&r=1dc4acb7-95d8-469c-ab76-703ed7579fd4-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&p=53&s=cpnIXOUlJ6hEK9ZWkNgq4FC_52E&cd=i)