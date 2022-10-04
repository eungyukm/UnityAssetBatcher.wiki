현재 프로젝트의 Input은 New Input System 1.3.0을 사용하고 있습니다.         

Input Action
============       
 - UnitCursorMode는 에셋을 배치할 시 의 모든 Input을 관리 합니다.        
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Input/Input_01.png]]        

 - Code       
```
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.InputSystem;

[CreateAssetMenu(menuName = "SO/InputReader", fileName = "InputReader")]
public class InputReader : ScriptableObject, GameInput.IUnitCursorModeActions
{
    private GameInput _gameInput;

    public UnityAction OnDeploymentMode = delegate {  };
    public UnityAction<Vector2> OnMouseLeftClickedAction = delegate {  };
    public UnityAction OnMouseLeftClickDownAction = delegate {  };
    public UnityAction OnMouseLeftClickUPAction = delegate {  };
    public UnityAction OnMouseRightClickAction = delegate {  };

    public UnityAction OnCtrlDownAction = delegate {  };
    public UnityAction OnCtrlUPAction = delegate {  };
    
    public Vector2 MousePos = new Vector2(0, 0);
    
    public UnityAction OnGrapPresseAction = delegate {  };
    public UnityAction OnScaleAction = delegate {  };
    public UnityAction OnRotationAction = delegate {  };
    
    public UnityAction OnXKeyAction = delegate {  };
    public UnityAction OnYKeyAction = delegate {  };
    public UnityAction OnZKeyAction = delegate {  };
    public UnityAction OnWKeyAction = delegate {  };
    
    public UnityAction<Vector2> OnMouseScrollAction = delegate(Vector2 arg0) {  };

    private InputMode _inputMode = InputMode.None;

    private void OnEnable()
    {
        if (_gameInput == null)
        {
            _gameInput = new GameInput();
            _gameInput.UnitCursorMode.SetCallbacks(this);
        }
        _gameInput.Enable();
    }
    
    private void OnDisable()
    {
        _gameInput.Disable();
    }
    
    public void ModeSwitch(InputMode inputMode)
    {
        Debug.Log("Mode : " + inputMode);
        switch (inputMode)
        {
            case InputMode.None:
                DeActivateInput();
                break;
            case InputMode.UnitCursor:
                DeActivateInput();
                OnUnitCursorModeStart();
                break;
        }
    }

    private void DeActivateInput()
    {
        _gameInput.UnitCursorMode.Disable();
    }


    public void OnUnitCursorModeStart()
    {
        _gameInput.UnitCursorMode.Enable();
    }

    public void OnMouse(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            Vector2 mousePoint = context.ReadValue<Vector2>();
            MousePos = mousePoint;
        }
    }

    public void OnMouseLeftClick(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Started)
        {
            OnMouseLeftClickDownAction?.Invoke();
        }
        else if (context.phase == InputActionPhase.Performed)
        {
            OnMouseLeftClickedAction?.Invoke(MousePos);
        }
        else if (context.phase == InputActionPhase.Canceled)
        {
            OnMouseLeftClickUPAction?.Invoke();
        }
    }

    public void OnKeyboardCtrl(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Started)
        {
            OnCtrlDownAction?.Invoke();
        }
        else if (context.phase == InputActionPhase.Performed)
        {
            
        }
        else if (context.phase == InputActionPhase.Canceled)
        {
            OnCtrlUPAction?.Invoke();
        }
    }

    public void OnGrap(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnGrapPresseAction?.Invoke();
        }
    }

    public void OnScale(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnScaleAction?.Invoke();
        }
    }

    public void OnRotation(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnRotationAction?.Invoke();
        }
    }

    public void OnKeyboardX(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnXKeyAction?.Invoke();
        }
    }

    public void OnKeyboardY(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnYKeyAction?.Invoke();
        }
    }

    public void OnKeyboardZ(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnZKeyAction?.Invoke();
        }
    }

    public void OnKeyboardW(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnWKeyAction?.Invoke();
        }
    }

    public void OnMouseScroll(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnMouseScrollAction?.Invoke(context.ReadValue<Vector2>());
        }
    }

    public void OnMouseRightClick(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            OnMouseRightClickAction?.Invoke();
        }
    }

    public Vector2 GetMousePos()
    {
        return MousePos;
    }

    public void OnMousPoint(InputAction.CallbackContext context)
    {
        if (context.phase == InputActionPhase.Performed)
        {
            Vector2 mousePoint = context.ReadValue<Vector2>();
            MousePos = mousePoint;
        }
    }
}
public enum InputMode
{
    None,
    UnitCursor,
}
```       

 - ScriptableObjects Name     
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Input/Input_02.png]]      

 - InGameInput은 실제 게임 내 Input을 관리 합니다.        
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Input/Input_03.png]]       

 - Code
```
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.Events;

[CreateAssetMenu(fileName = "InputReader", menuName = "Game/Game Input Reader")]
public class GameInputReader : ScriptableObject, InGameInput.IGameplayActions, InGameInput.IDialoguesActions
{
	// Gameplay
	public event UnityAction jumpEvent;
	public event UnityAction jumpCanceledEvent;
	public event UnityAction attackEvent;
	public event UnityAction interactEvent; // Used to talk, pickup objects, interact with tools like the cooking cauldron
	public event UnityAction extraActionEvent; // Used to bring up the inventory
	public event UnityAction pauseEvent;
	public event UnityAction cancelEvent;
	public event UnityAction<Vector2> moveEvent;
	public event UnityAction<Vector2, bool> cameraMoveEvent;
	public event UnityAction enableMouseControlCameraEvent;
	public event UnityAction disableMouseControlCameraEvent;

	// Dialogue
	public event UnityAction advanceDialogueEvent = delegate { };
	public event UnityAction onMoveSelectionEvent = delegate { };

	private InGameInput gameInput;

	private void OnEnable()
	{
		if (gameInput == null)
		{
			gameInput = new InGameInput();
			gameInput.Gameplay.SetCallbacks(this);
			gameInput.Dialogues.SetCallbacks(this);
		}

		EnableGameplayInput();
	}

	private void OnDisable()
	{
		DisableAllInput();
	}

	public void OnAttack(InputAction.CallbackContext context)
	{
		if (attackEvent != null
			&& context.phase == InputActionPhase.Performed)
			attackEvent.Invoke();
	}

	public void OnExtraAction(InputAction.CallbackContext context)
	{
		if (extraActionEvent != null
			&& context.phase == InputActionPhase.Performed)
			extraActionEvent.Invoke();
	}

	public void OnInteract(InputAction.CallbackContext context)
	{
		if (interactEvent != null
			&& context.phase == InputActionPhase.Performed)
			interactEvent.Invoke();
	}

	public void OnJump(InputAction.CallbackContext context)
	{
		if (jumpEvent != null
			&& context.phase == InputActionPhase.Performed)
			jumpEvent.Invoke();

		if (jumpCanceledEvent != null
			&& context.phase == InputActionPhase.Canceled)
			jumpCanceledEvent.Invoke();
	}

	public void OnMove(InputAction.CallbackContext context)
	{
		if (moveEvent != null)
		{
			moveEvent.Invoke(context.ReadValue<Vector2>());
		}
	}

	public void OnPause(InputAction.CallbackContext context)
	{
		if (pauseEvent != null
			&& context.phase == InputActionPhase.Performed)
			pauseEvent.Invoke();
	}

	public void OnRotateCamera(InputAction.CallbackContext context)
	{
		if (cameraMoveEvent != null)
		{
			cameraMoveEvent.Invoke(context.ReadValue<Vector2>(), IsDeviceMouse(context));
		}
	}

	public void OnMouseControlCamera(InputAction.CallbackContext context)
	{
		if (context.phase == InputActionPhase.Performed)
			enableMouseControlCameraEvent?.Invoke();

		if (context.phase == InputActionPhase.Canceled)
			disableMouseControlCameraEvent?.Invoke();
	}

	public void OnCancel(InputAction.CallbackContext context)
	{
		if (context.phase == InputActionPhase.Performed)
		{
			cancelEvent?.Invoke();
		}
	}

	private bool IsDeviceMouse(InputAction.CallbackContext context) => context.control.device.name == "Mouse";

	public void OnMoveSelection(InputAction.CallbackContext context)
	{
		if (context.phase == InputActionPhase.Performed)
			onMoveSelectionEvent();
	}

	public void OnAdvanceDialogue(InputAction.CallbackContext context)
	{
		if (context.phase == InputActionPhase.Performed)
			advanceDialogueEvent();
	}


	public void EnableDialogueInput()
	{
		gameInput.Dialogues.Enable();
		gameInput.Gameplay.Disable();
	}

	public void EnableGameplayInput()
	{
		gameInput.Gameplay.Enable();
		gameInput.Dialogues.Disable();
	}

	public void DisableAllInput()
	{
		gameInput.Gameplay.Disable();
		gameInput.Dialogues.Disable();
	}
}
```

 - ScriptableObjects Name      
[[https://github.com/eungyukm/UnityAssetBatcher/blob/main/Docs/Input/Input_04.png]]       