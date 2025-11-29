import flet as ft
import csv
import os
from datetime import datetime

# --- Data Loading (Same data as before) ---
PRODUCTS_DB = [
    {"code": "WBET0031", "name": "BETADINE SURG.SCRUB 500 ML", "pts": 784.39, "ptr": 852.6, "mrp": 1065.75},
    {"code": "WBET0032", "name": "BETADINE SURG.SCR 50 ML", "pts": 78.44, "ptr": 85.26, "mrp": 106.58},
    {"code": "WBET0072", "name": "BETADINE STD MICR.5% SOL. 500 ML", "pts": 173.88, "ptr": 189.0, "mrp": 136.25},
    {"code": "WBET0074", "name": "BETADINE STD.MICRO.SOL. 1000 ML", "pts": 347.76, "ptr": 378.0, "mrp": 472.5},
    {"code": "WBET0084", "name": "BETADINE OINTMENT 10% 20 GM", "pts": 96.75, "ptr": 105.17, "mrp": 131.46},
    {"code": "WBET0092", "name": "BETADINE SOL. 10% 500 ML", "pts": 378.67, "ptr": 411.6, "mrp": 514.5},
    {"code": "WBET0097", "name": "BETADINE SOL. 10% 100 ML", "pts": 75.73, "ptr": 82.32, "mrp": 102.9},
    {"code": "WBET0103", "name": "BETADINE VAGINAL PESSARIES 10*1s", "pts": 183.21, "ptr": 203.57, "mrp": 267.18},
    {"code": "WBET0111", "name": "BETADINE SPR.POWDER 10 GM", "pts": 122.06, "ptr": 135.62, "mrp": 178.0},
    {"code": "WBET0152", "name": "BETADINE OINTMENT 125 GM", "pts": 296.04, "ptr": 328.93, "mrp": 431.71},
    {"code": "WBET0153", "name": "BETADINE OINTMENT 250 GM", "pts": 517.5, "ptr": 575.0, "mrp": 754.68},
    {"code": "WBET0158", "name": "BETADINE OINTMENT 5% 25 GM", "pts": 68.46, "ptr": 76.07, "mrp": 99.94},
    {"code": "WBET0211", "name": "BETADINE GARGLE 2% MINT. 50 ML", "pts": 130.5, "ptr": 145.0, "mrp": 190.31},
    {"code": "WBET0212", "name": "BETADINE GARGLE 2% MINT. 100 ML", "pts": 214.71, "ptr": 238.57, "mrp": 313.12},
    {"code": "WBET0241", "name": "BETADINE FIRST AID SOL. 4% 50 ML", "pts": 68.39, "ptr": 74.34, "mrp": 92.92},
    {"code": "WBET0251", "name": "BETADINE VAGINAL DOUCHE 200 ML", "pts": 132.92, "ptr": 144.48, "mrp": 192.64},
    {"code": "WBET0271", "name": "BETADINE ALCOHOLIC HAND RUB 200 ML", "pts": 62.27, "ptr": 73.6, "mrp": 103.04},
    {"code": "WCNI0013", "name": "CARNITOR INJECTION 5*5 ML", "pts": 453.21, "ptr": 535.71, "mrp": 750.0},
    {"code": "WCON0011", "name": "CONTRACTUBEX GEL 20 GM", "pts": 1052.36, "ptr": 1169.29, "mrp": 1534.68},
    {"code": "WCRN0017", "name": "WINZEST 500 TABS 1*10s", "pts": 298.93, "ptr": 332.14, "mrp": 435.93},
    {"code": "WCRO0011", "name": "WINZEST PLUS TABLETS 1 *10", "pts": 142.39, "ptr": 158.21, "mrp": 207.65},
    {"code": "WDIC0011", "name": "DICLOMOL TAB. 5*10", "pts": 793.92, "ptr": 441.07, "mrp": 578.9},
    {"code": "WDIC0101", "name": "DICLOMOL SP 10 TABLET 10*10", "pts": 734.14, "ptr": 815.71, "mrp": 1070.6},
    {"code": "WEVA0011", "name": "EVAFOS 8 GM", "pts": 390.21, "ptr": 433.57, "mrp": 569.06},
    {"code": "WGON0011", "name": "GONABLOK 50 CAPSULES 3*10", "pts": 457.07, "ptr": 507.86, "mrp": 666.54},
    {"code": "WGON0021", "name": "GONABLOK 100 CAPSULES 3*10", "pts": 1008.64, "ptr": 1120.71, "mrp": 1470.93},
    {"code": "WGON0031", "name": "GONABLOK-200 CAPSULES 3*10", "pts": 2179.29, "ptr": 2421.43, "mrp": 3178.11},
    {"code": "WHEP0016", "name": "HEPA MERZ TABLETS 10*10", "pts": 1883.57, "ptr": 2092.86, "mrp": 2746.8},
    {"code": "WHEP0023", "name": "HEPA MERZ INFUSION 5*10", "pts": 1334.0, "ptr": 1664.29, "mrp": 2184.35},
    {"code": "WHEP0037", "name": "HEPA MERZ GRANULES 10*1*5", "pts": 2140.71, "ptr": 2378.57, "mrp": 3121.8},
    {"code": "WHEP0083", "name": "HEPA MERZ OA SYRUP 100 ML", "pts": 345.21, "ptr": 383.57, "mrp": 503.43},
    {"code": "WMOV0011", "name": "MOVICOL 10*13.81", "pts": 440.36, "ptr": 489.29, "mrp": 642.1},
    {"code": "WMOV0031", "name": "MOVICOL PAEDIATRIC 3*6.85 GM", "pts": 109.93, "ptr": 122.14, "mrp": 160.26},
    {"code": "WMOV0042", "name": "MOVICOL LIQUID 200 ML", "pts": 248.14, "ptr": 275.71, "mrp": 361.87},
    {"code": "WMTH0011", "name": "MYOSPAS TH4 3*10", "pts": 624.09, "ptr": 693.43, "mrp": 910.11},
    {"code": "WMYD0011", "name": "MYOSPAS-D-TABLETS 5*10", "pts": 1105.71, "ptr": 1228.57, "mrp": 1612.5},
    {"code": "WMYF0011", "name": "ONCE HEAL BALM 50GM", "pts": 106.78, "ptr": 118.64, "mrp": 175.0},
    {"code": "WMYS0011", "name": "MYOSPAS TABLET 5*10", "pts": 1157.14, "ptr": 642.86,843.75},
    {"code": "WMYT0011", "name": "MYOSPAS ET 4 TABLETS 5*10", "pts": 628.46, "ptr": 742.86, "mrp": 1040.0},
    {"code": "WMZF0011", "name": "MYOSPAZ FORTE TAB. 5*10", "pts": 1306.61, "ptr": 1451.79, "mrp": 1905.45},
    {"code": "WNUS0091", "name": "NUSOWIN POWDER 200GM", "pts": 412.47, "ptr": 458.31, "mrp": 601.0},
    {"code": "WNUS0101", "name": "NUSOWIN ADULT VANILLA 200GM", "pts": 239.19, "ptr": 265.76, "mrp": 348.81},
    {"code": "WUDI001H", "name": "UDIHEP TABLETS 10*10", "pts": 2454.86, "ptr": 2727.62, "mrp": 3580.0},
    {"code": "WUDI0021", "name": "UDIHEP FORTE TABLETS 5*10", "pts": 2100.0, "ptr": 2333.33, "mrp": 3062.5},
    {"code": "WURG0071", "name": "WINZEST F", "pts": 272.57, "ptr": 302.86, "mrp": 397.5}
]

PRODUCT_OPTIONS = [
    ft.dropdown.Option(
        key=p["code"],
        text=f"{p['code']} - {p['name']}"
    ) for p in PRODUCTS_DB
]
PRODUCT_MAP = {p["code"]: p for p in PRODUCTS_DB}

def main(page: ft.Page):
    page.title = "Win-Medicare Calculator"
    page.theme_mode = ft.ThemeMode.LIGHT
    page.padding = 10
    page.scroll = ft.ScrollMode.ADAPTIVE
    page.bgcolor = "#f0f2f5"

    cart_items = []

    # --- Totals Variables ---
    txt_total_value = ft.Text("0.00", weight="bold", size=16)
    txt_cd_value = ft.Text("0.00", weight="bold", size=16, color="red")
    txt_net_value = ft.Text("0.00", weight="bold", size=16)
    txt_gst_value = ft.Text("0.00", weight="bold", size=16)
    txt_grand_total = ft.Text("0.00", weight="bold", size=20, color="green")

    # --- UI Elements ---
    dd_product = ft.Dropdown(
        label="Select Product",
        options=PRODUCT_OPTIONS,
        width=400,
        enable_filter=True,  # Allows typing to search
    )
    
    txt_qty = ft.TextField(label="Units", value="0", keyboard_type=ft.KeyboardType.NUMBER, width=100)

    # Table
    dt_cart = ft.DataTable(
        columns=[
            ft.DataColumn(ft.Text("Code")),
            ft.DataColumn(ft.Text("Product")),
            ft.DataColumn(ft.Text("PTS"), numeric=True),
            ft.DataColumn(ft.Text("Units"), numeric=True),
            ft.DataColumn(ft.Text("Value"), numeric=True),
            ft.DataColumn(ft.Text("Action")),
        ],
        rows=[],
        border=ft.border.all(1, "grey"),
        border_radius=10,
        vertical_lines=ft.border.BorderSide(1, "grey"),
    )

    def calculate_totals():
        total_prod = sum(item['value'] for item in cart_items)
        cash_disc = total_prod * 0.015
        val_after_cd = total_prod - cash_disc
        gst_amt = val_after_cd * 0.05
        grand_total = val_after_cd + gst_amt

        txt_total_value.value = f"{total_prod:,.2f}"
        txt_cd_value.value = f"{cash_disc:,.2f}"
        txt_net_value.value = f"{val_after_cd:,.2f}"
        txt_gst_value.value = f"{gst_amt:,.2f}"
        txt_grand_total.value = f"{grand_total:,.2f}"
        page.update()

    def add_item(e):
        if not dd_product.value or not txt_qty.value:
            return
        
        try:
            qty = int(txt_qty.value)
            if qty <= 0: raise ValueError
        except:
            page.snack_bar = ft.SnackBar(ft.Text("Please enter valid quantity!"))
            page.snack_bar.open = True
            page.update()
            return

        prod = PRODUCT_MAP[dd_product.value]
        line_val = prod['pts'] * qty
        
        item = {
            "code": prod['code'],
            "name": prod['name'],
            "pts": prod['pts'],
            "ptr": prod['ptr'],
            "mrp": prod['mrp'],
            "units": qty,
            "value": line_val
        }
        cart_items.append(item)
        
        # Add row to table
        dt_cart.rows.append(
            ft.DataRow(cells=[
                ft.DataCell(ft.Text(item['code'])),
                ft.DataCell(ft.Text(item['name'], width=150, no_wrap=False)), # Wrap text for mobile
                ft.DataCell(ft.Text(f"{item['pts']:.2f}")),
                ft.DataCell(ft.Text(str(item['units']))),
                ft.DataCell(ft.Text(f"{item['value']:.2f}")),
                ft.DataCell(
                    ft.IconButton(
                        icon=ft.icons.DELETE, 
                        icon_color="red",
                        data=item, # Store item ref
                        on_click=remove_item
                    )
                ),
            ])
        )
        
        txt_qty.value = "0"
        calculate_totals()
        page.update()

    def remove_item(e):
        item_to_remove = e.control.data
        if item_to_remove in cart_items:
            index = cart_items.index(item_to_remove)
            del cart_items[index]
            del dt_cart.rows[index]
            calculate_totals()
            page.update()

    # --- File Export Logic ---
    def save_file_result(e: ft.FilePickerResultEvent):
        if e.path:
            try:
                with open(e.path, 'w', newline='') as f:
                    writer = csv.writer(f)
                    writer.writerow(["Win-Medicare Pvt. Limited - Internal Circulation Only"])
                    writer.writerow([f"Date: {datetime.now().strftime('%d-%m-%Y')}"])
                    writer.writerow([])
                    writer.writerow(["Code", "Product", "PTS", "PTR", "MRP", "Units", "Value"])
                    for item in cart_items:
                        writer.writerow([item['code'], item['name'], item['pts'], item['ptr'], item['mrp'], item['units'], item['value']])
                    
                    writer.writerow([])
                    writer.writerow(["", "", "", "", "", "Total Value", txt_total_value.value])
                    writer.writerow(["", "", "", "", "", "Cash Disc (1.5%)", txt_cd_value.value])
                    writer.writerow(["", "", "", "", "", "GST (5%)", txt_gst_value.value])
                    writer.writerow(["", "", "", "", "", "Grand Total", txt_grand_total.value])
                
                page.snack_bar = ft.SnackBar(ft.Text(f"Saved to {e.path}"), bgcolor="green")
                page.snack_bar.open = True
                page.update()
            except Exception as ex:
                page.snack_bar = ft.SnackBar(ft.Text(f"Error saving: {ex}"), bgcolor="red")
                page.snack_bar.open = True
                page.update()

    file_picker = ft.FilePicker(on_result=save_file_result)
    page.overlay.append(file_picker)

    def export_click(e):
        if not cart_items:
            page.snack_bar = ft.SnackBar(ft.Text("Cart is empty!"))
            page.snack_bar.open = True
            page.update()
            return
        file_picker.save_file(dialog_title="Save Invoice", file_name="invoice.csv")

    # --- Layout Construction ---
    
    # Header
    header = ft.Container(
        content=ft.Column([
            ft.Text("Win-Medicare Pvt. Limited", size=20, weight="bold"),
            ft.Text("Region: Lucknow | Internal Use Only", size=12, color="grey"),
        ]),
        padding=10
    )

    # Input Section
    input_row = ft.Column([
        dd_product,
        ft.Row([txt_qty, ft.ElevatedButton("Add", on_click=add_item, bgcolor="#3B8ED0", color="white")], alignment="spaceBetween")
    ])

    # Totals Section
    totals_container = ft.Container(
        content=ft.Column([
            ft.Row([ft.Text("Product Value:"), txt_total_value], alignment="spaceBetween"),
            ft.Row([ft.Text("Less Cash Disc (1.5%):"), txt_cd_value], alignment="spaceBetween"),
            ft.Divider(),
            ft.Row([ft.Text("Net Value:"), txt_net_value], alignment="spaceBetween"),
            ft.Row([ft.Text("GST (5%):"), txt_gst_value], alignment="spaceBetween"),
            ft.Divider(),
            ft.Row([ft.Text("Grand Total:", size=18, weight="bold"), txt_grand_total], alignment="spaceBetween"),
        ]),
        bgcolor="white",
        padding=15,
        border_radius=10,
        margin=ft.margin.only(top=20)
    )

    page.add(
        header,
        ft.Container(input_row, bgcolor="white", padding=15, border_radius=10),
        ft.Text("Cart Items", weight="bold", size=16, margin=ft.margin.only(top=20, bottom=5)),
        ft.Column([dt_cart], scroll=ft.ScrollMode.ADAPTIVE, height=300), # Scrollable table
        totals_container,
        ft.ElevatedButton("Export CSV", on_click=export_click, bgcolor="green", color="white", width=page.window_width)
    )

ft.app(target=main)
