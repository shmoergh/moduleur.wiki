As a next step in the build process you'll need to obtain the components that has to be soldered manually. We designed the Moduleur so that it restricts manually-built components to through-hole only and to use only common components that are easy to get or substitute if they go out of stock.

For the through-hole components you'll find a `[module-name]-full-bom.csv` file in the individual board folders (e.g. the VCF UI board's full BOM file is [here](https://github.com/shmoergh/moduleur/blob/main/modules/04-vcf/electronics/ui/vcf-ui-full-bom.csv)) — this file contains a vendor and a product number + URL for each component. The vendor is usually Mouser but of course you can get your components from other vendors like Digikey or Tayda.

### ⚠️ GOTCHAS

> Both Core and UI boards have through-hole components that you'll need to order.

> The full BOM files contain both the SMD _and_ the through-hole components. If you use JLCPCB to assemble the SMD components, obviously you need to only order components the components where the vendor is _not_ JLCPCB. 

<br>

# Pots

We mostly use 25mm tall Bournes `PTV09-A` type of pots on the Moduleur, but other pots with the same footprint will work. Also, you can use 20mm tall pots, we just went with the 25mm because they look better 😎 

<br>

# Pot caps

We use [Thonk Tall Trimmer Tops](https://www.thonk.co.uk/shop/tall-trimmer-toppers/) for most pots. They work on flat/D-shaft and knurled pots as well.