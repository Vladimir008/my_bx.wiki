<pre>
$arCompanys = [];
$db_result = \Bitrix\Crm\Timeline\Entity\TimelineTable::getList([
		'limit' => 5000,
		'filter' => [
				
				'TYPE_ID' => \Bitrix\Crm\Timeline\TimelineType::COMMENT,
				'TYPE_CATEGORY_ID' => 0,
				'CRM_TIMELINE_ENTITY_TIMELINE_BILDING_ENTITY_TYPE_ID' => 4,
				'%COMMENT' => 'прайс',
		],
		'order' => [
				'ID' => 'DESC',
		],
		'select' => [
				'ID',
				'TYPE_ID',
				'TYPE_CATEGORY_ID',
				'COMMENT',
				'BILDING',
				'COMPANY',
				'COMPANY.UF_CRM_5E411AF59FFE6',
				'GROUP_ID' => 'CRM_TIMELINE_ENTITY_TIMELINE_COMPANY_UF_CRM_5E411AF59FFE6'
		],
		'runtime' =>[
				'BILDING' => [
						'data_type' => '\Bitrix\Crm\Timeline\Entity\TimelineBindingTable',
						'reference' => array(
								'=this.ID' => 'ref.OWNER_ID'
						),
						'join_type' => 'left'
				],
				'COMPANY' => [
						'data_type' => '\Bitrix\Crm\CompanyTable',
						'reference' => array(
								'=this.CRM_TIMELINE_ENTITY_TIMELINE_BILDING_ENTITY_ID' => 'ref.ID'
						),
						'join_type' => 'left'
				],
		],
		
]);
while($arCompany = $db_result->fetch()){
	echopre($arCompany);
	$arCompanys[$arCompany['GROUP_ID']] = $arCompany;
}

</pre>

и ещё полезная статья https://maxyc.medium.com/bitrix-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D1%81-orm-7a5207e2d45b