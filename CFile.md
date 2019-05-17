```
if(!empty( $arResult[PROPERTIES][FILES][VALUE] )){

				 
		$arrayPdf = []; 		 


 			foreach($arResult[PROPERTIES][FILES][VALUE] as $arItem): 

				 $resItem = CFile::GetByID( $arItem ); 

				 $result = $resItem->GetNext(); 

				 $pathFile = CFile::GetPath( $result['ID'] ); 

				 $ext = substr($pathFile, -3);


				 if( $ext == 'htm'){

				 	$endPath = $_SERVER['DOCUMENT_ROOT']."$pathFile"; 
 
 					$file = file_get_contents("$endPath", false );

					$file = mb_convert_encoding($file, "Windows-1251", "UTF-8");
					 
					echo $file; 


				 } else if ($ext == 'pdf'){
				  
				  $arrayPdf[] = $result; 

				 }

			endforeach; 

			//Обработка массива pdf

			echo '</br>'; 
			echo '</br>';
			echo "<h2>Документы</h2>"; 

			foreach($arrayPdf as $itemPdf):

			$pathFilePdf = CFile::GetPath( $itemPdf['ID'] );

			$resPdf = CFile::GetByID( $itemPdf['ID'] ); 

			$resItemPdf = $resPdf->GetNext(); 

			?>
			<a href="<?=$pathFilePdf; ?>" target = "_blank"> <?=$resItemPdf['DESCRIPTION'];  ?> </a> </br>

			<?
			endforeach; 
 } 
```