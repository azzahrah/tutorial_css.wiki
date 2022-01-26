
    <style>
		smart-tabs-window{
			--smart-primary:red;
			--smart-background: orange;
			--smart-font-size:12px;

			--smart-window-default-height: 150px;
			--smart-widnow-default-width: 200px;
			--smart-window-header-height: 25px;
			--smart-window-header-padding: 0px 10px;

		}
		smart-splitter-item{
			size:1px;
		}
		smart-splitter-bar{
			--smart-splitter-bar-size:3;
		}
		smart-tabs{
			--smart-tabs-header-padding:0px;
			--smart-tab-item-padding:5px;
			--smart-tab-item-text-transform:capitalize;
			--smart-item-border-radius:0px;
			--smart-border-bottom-left-radius:0px;
			--smart-border-radius:50px;
			--smart-item-border-top-left-radius:6px;
			--smart-item-border-top-right-radius:6px;
			--smart-item-border-bottom-left-radius:0px;
			--smart-item-border-bottom-right-radius:0px;


			--smart-border:1px solid red;
			--smart-outline:cyan;
			--smart-font-size:12px;
			--smart-font-color:white;

			--smart-color:red;
			--smart-tabs-header-button-size:50px;
			--smart-primary:transparent;
			--smart-background: #031a02;

			--smart-surface: #213da1;
			--smart-surface-color: #fcfcfb;

			--smart-ui-state-selected: #031a02;

			--smart-ui-state-color-selected:transparent;
			--smart-ui-state-border-selected: #f6d407;
			--smart-ui-state-color-focus: #f6d407;
			--smart-ui-state-active:red;
			--smart-ui-state-focus:white;

			color:blueviolet;
		}
/*Menghilangkan margin dan pading, tab didalm docking layout*/
        smart-tab-item{
            padding: 0px;
            margin: 0px;
        }
        .smart-window.smart-tabs-window smart-tab-item{
            padding: 0px;
            margin: 0px;
        }
        smart-tab-item >.smart-container{
            padding: 0px;
            margin: 0px;
        }
	</style>