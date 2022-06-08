Grid System
================    
01. UnitGrid
```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using CodeMonkey.Utils;

/// <summary>
/// Unit들을 배치하기 위한 Grid
/// </summary>
public class UnitGrid
{
    private int width;
    private int height;
    private float cellSize;
    private int[,] gridArray;
    
    public event EventHandler<OnGridValueChangedEventArgs> OnGridValueChanged;
    public class OnGridValueChangedEventArgs : EventArgs {
        public int x;
        public int z;
    }
    
    public UnitGrid(int width, int height, float cellSize)
    {
        this.width = width;
        this.height = height;
        this.cellSize = cellSize;

        gridArray = new int[width, height];
        // Debug.Log(width + " : " + height);
        
        TextMesh[,] debugTextArray = new TextMesh[width, height];
        
        for (int x = 0; x < gridArray.GetLength(0); x++)
        {
            for (int z = 0; z < gridArray.GetLength(1); z++)
            {
                debugTextArray[x, z] = UtilsClass.CreateWorldText(gridArray[x, z].ToString(), null, GetWorldCenterPosition(x, z), Mathf.FloorToInt(cellSize * 5), Color.white, TextAnchor.MiddleCenter);
                // Debug.Log(x + " : " + z);

                Debug.DrawLine(GetWorldPosition(x, z), GetWorldPosition(x, z +1), Color.blue, 100f);
                Debug.DrawLine(GetWorldPosition(x, z), GetWorldPosition(x + 1, z), Color.blue, 100f);
            }
        }
        Debug.DrawLine(GetWorldPosition(0, height), GetWorldPosition(width,height), Color.blue, 100f);
        Debug.DrawLine(GetWorldPosition(width, 0), GetWorldPosition(width,height), Color.blue, 100f);
        
        OnGridValueChanged += (object sender, OnGridValueChangedEventArgs eventArgs) => {
            debugTextArray[eventArgs.x, eventArgs.z].text = gridArray[eventArgs.x, eventArgs.z].ToString();
        };
    }

    private Vector3 GetWorldPosition(int x, int z)
    {
        return new Vector3(x,0, z) * cellSize;
    }

    private Vector3 GetWorldCenterPosition(int x, int z)
    {
        return new Vector3( x,0,  z) * cellSize + new Vector3(cellSize, 0, cellSize) * 0.5f;
    }

    public void SetValue(int x, int z, int value)
    {
        if (x >= 0 && z >= 0 && x < width && z < height)
        {
            // Debug.Log("Value : " + value);
            gridArray[x, z] += value;
            if (OnGridValueChanged != null)
            {
                OnGridValueChanged(this, new OnGridValueChangedEventArgs { x = x, z = z });             
            }
        }
    }

    private void GetXZ(Vector3 wolrdPositon, out int x, out int z)
    {
        // Debug.Log("wolrd x vlaue : " + wolrdPositon.x + " z: " + wolrdPositon.z + "y : " + wolrdPositon.y);
        x = Mathf.FloorToInt(wolrdPositon.x / cellSize);
        z = Mathf.FloorToInt(wolrdPositon.z / cellSize);
        // Debug.Log("world Pos X : " + x + "Pos Z" + z);
    }

    public void SetValue(Vector3 worldPositon, int value)
    {
        int x, z;
        GetXZ(worldPositon, out x, out z);
        // Debug.Log("Get X : " + x + "Get Z : " + z);
        SetValue(x,z, value);
    }

    public void Print()
    {
        for (int x = 0; x < gridArray.GetLength(0); x++)
        {
            for (int z = 0; z < gridArray.GetLength(1); z++)
            {
                Debug.Log("Value : " + x + " : " + z + " v : " + gridArray[x,z]);
            }
        }
    }
}
```     
YouTube
=============    
<https://www.youtube.com/watch?v=waEsGu--9P8>

Reference
================     
<https://simpleneed.tistory.com/14>
<https://docs.unity3d.com/kr/530/ScriptReference/Camera.ScreenToWorldPoint.html>

