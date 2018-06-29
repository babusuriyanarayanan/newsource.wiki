<div *ngIf="navbarBoolean">
  <app-navbar #navbar class="headerBar"></app-navbar>
</div>

<router-outlet></router-outlet>

<div *ngIf="sidebarBoolean">
  <shortcut-sidebar [autoTriggerHome]= "isMainMenu"></shortcut-sidebar>
</div>

<div *ngIf="loginbarBoolean">
  <user-loginbar></user-loginbar>
</div>

<modal-box #modal></modal-box>

<div id="app-loader"></div>

<div id="error-modal" class="modal-wrap">
  <div class="modal-container">
    <div class="modal-icon-wrap" style="height: 130px;">
      <div>
        <i class="melco-icon_close modal-close" aria-hidden="true" (click)="closeSuccessModal()"></i>
        <i class="fa fa-exclamation-triangle modal-status" aria-hidden="true"></i>
      </div>
    </div>
    <div class="modal-message">
      <p id="error-message" class="info-txt"></p>
      <br/>
    </div>
  </div>
</div>

<p-dialog header="{{ 'GLOBAL.TEXT.INFORMATION' | translate }}" [resizable]="false" [responsive]="false" [closeOnEscape]="false" [(visible)]="isErrorDialogVisible" (onHide)="onErrorDialogClose()">
  <p>{{ errorDialogMessage }}</p>
  <p-footer>
    <div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix">
      <button pButton type="button" label="{{ 'GLOBAL.BUTTON.OK' | translate }}" (click)="onErrorDialogClose()"></button>
    </div>
  </p-footer>
</p-dialog>