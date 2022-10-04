Scene Architecture
===============      
01. 아래는 Scene Architecture 입니다.         
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Scene%20Architecture/Scene%20Architecture_01.png]]         

02. Scene 전환 Flow       
 - Initialization > Login > AssetBatcher > InGame 씬 전환 순서 입니다.       
 - PersistentManager는 지속적으로 Scene을 관리 합니다.        
 - GamePlay는 GamePlay 필요한 Manager를 가지고 있습니다.       
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Scene%20Architecture/Scene%20Architecture_02.png]]      
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Scene%20Architecture/Scene%20Architecture_03.png]]       
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Scene%20Architecture/Scene%20Architecture_04.png]]       
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Scene%20Architecture/Scene%20Architecture_05.png]]       
