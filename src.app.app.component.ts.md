import { Injectable, Component, OnInit, ViewChild, HostListener } from "@angular/core";
import { Router, NavigationEnd } from "@angular/router";
import { TranslateService } from "ng2-translate";
import { ModalBoxComponent } from "./componentLib/modal-box/modal-box.component";
import { MCEBase } from "./services/mce.base";
import { HttpOauth } from "./modules/TechRefresh/share/injectable/http-oauth";
import { ActionService } from "./services/action.service";
import { CageReferenceDataMappingService } from "./modules/TechRefresh/share/services/cage/reference-data-mapping.service";
import { ShareDeviceService } from "./modules/TechRefresh/share/services/device/device.service";
import { ShareUserService } from "./modules/TechRefresh/share/services/user/user.service";
import { TemplateService } from "./services/template.service";
import { TimeZoneService } from "./services/cage/time.convertor";
import { UnauthService } from "./common/services/unauth.service";

@Injectable()

@Component({
  selector: "app-root",
  templateUrl: "./app.component.html",
  styleUrls: ["./app.component.css", "./scss/common.scss"]
})

export class AppComponent implements OnInit {

  @HostListener("copy", ["$event"]) onCopy(e) {
    e.preventDefault();
    return false;
  }

  @HostListener("window:beforeunload") onClose(e) {
    let userName = this.shareUserService.getUserName() || "";

    if (userName.toLowerCase().indexOf("selenium") == -1) {
      localStorage.clear();
    }
  }

  //To get modal popup component
  @ViewChild("modal") modal: ModalBoxComponent;

  navbarBoolean: Boolean = false;
  sidebarBoolean: Boolean = false;
  loginbarBoolean: Boolean = false;
  isMainMenu: Boolean = false;

  errorDialogMessage: string = "";
  isErrorDialogVisible: Boolean = false;

  constructor(
    private router: Router,
    private translateService: TranslateService,
    private mceBase: MCEBase,
    private httpOauth: HttpOauth,
    private actionService: ActionService,
    private cageReferenceDataMappingService: CageReferenceDataMappingService,
    private shareDeviceService: ShareDeviceService,
    private shareUserService: ShareUserService,
    private templateService: TemplateService,
    private timeService: TimeZoneService,
    private unauthService: UnauthService
  ) {
    this.router.events.filter((event) => event instanceof NavigationEnd).subscribe((event: NavigationEnd) => {
      this.actionService.closeloader();

      if (["/start", "/login"].indexOf(event.urlAfterRedirects) != -1) {
        this.navbarBoolean = false;
        this.sidebarBoolean = false;
        this.loginbarBoolean = false;
        this.isMainMenu = false;
      } else if (event.urlAfterRedirects.indexOf("/main-menu") != -1) {
        this.navbarBoolean = false;
        this.sidebarBoolean = true;
        this.loginbarBoolean = false;
        this.isMainMenu = true;
      } else if (event.urlAfterRedirects.indexOf("/Maintenance/") != -1) {
        this.navbarBoolean = true;
        this.sidebarBoolean = false;
        this.loginbarBoolean = false;
        this.isMainMenu = false;
      } else {
        this.navbarBoolean = true;
        this.sidebarBoolean = true;
        this.loginbarBoolean = true;
        this.isMainMenu = false;
      }
    });

    this.templateService.init().then((data) => {
      var localeArr = [];

      this.templateService.appConfig["locales"].forEach((item) => {
        localeArr.push(item.value);
      });

      this.translateService.addLangs(localeArr);

      //Setting defalult language
      let defaultLang = this.templateService.appConfig["defaultLocale"]["lang"];
      this.translateService.setDefaultLang(defaultLang);
      this.translateService.use(defaultLang);

      this.router.initialNavigation();

      this.unauthService.unauthAccess.subscribe((event) => {
        this.errorDialogMessage = "Session Timeout! Please login again.";
        this.isErrorDialogVisible = true;
      });

      this.httpOauth.errorEventEmitter.subscribe((error) => {
        if (error == "Invalid Token") {
          this.errorDialogMessage = "Session Timeout! Please login again.";
        } else {
          this.errorDialogMessage = error;
        }

        this.isErrorDialogVisible = true;
      });
    });
  }

  ngOnInit() {
    this.cageReferenceDataMappingService.getMappingData();
  }

  showNavbar(header: string) {
    this.navbarBoolean = true;
  }

  hideNavbar() {
    this.navbarBoolean = false;
  }

  closeSuccessModal() {
    let element = document.getElementById("error-modal");
    element.classList.remove("modal-visible");
  }

  //To show a success modal
  success(location, msg, event = "", isGlobal = false, type = "primary", locationList = null, quaternaryMsg = "") {
    this.modal.success(location, msg, isGlobal, event, type, locationList, quaternaryMsg);
  }

  successWithLocation(location, msg, event = "", isGlobal = false, type = "primary", secondaryLocation = null, quaternaryMsg = "") {
    this.modal.success(location, msg, isGlobal, event, type, secondaryLocation, quaternaryMsg);
  }

  //To show a error modal
  error(msg) {
    this.modal.error(msg);
  }

  close() {
    this.modal.cancel();
  }

  onErrorDialogClose() {
    this.isErrorDialogVisible = false;
    this.logoff();
  }

  logoff() {
    this.mceBase.setGlobalEvent("onLogoutClick");
    this.cageReferenceDataMappingService.clearMappingData();
    this.shareDeviceService.clearDeviceInfo();

    let lastEvent = localStorage.getItem("currentEvent");
    localStorage.clear();
    localStorage.setItem("currentEvent", lastEvent);

    if (!/login|start/.test(this.router.url)) {
      localStorage.setItem("redirectUrl", this.router.url);
    }
  }
}