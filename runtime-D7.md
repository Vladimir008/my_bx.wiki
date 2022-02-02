<pre>$arActivity = \Bitrix\Crm\ActivityTable::getList([
		'select' => [
			"ID",
	                 "OWNER_ID",
	                 'OWNER_TYPE_ID',
	                 'SUBJECT',
			'DESCRIPTION',
	                'DEADLINE',
	                'DEAL',
	                'DEAL.UF_CRM_1581074867100', 
	                'CONTACT',
	                'CONTACT.UF_CRM_5E411AF591A27',
	                'COMPANY',
	                'COMPANY.UF_CRM_5E411AF59FFE6'
		],
		'limit'=>100,
		'filter'=>[
				'TYPE_ID'=> [\CCrmActivityType::Call],
				'COMPLETED' => 'N',
				'RESPONSIBLE_ID' => 3086,
				"PROVIDER_TYPE_ID" => 'CALL',
		],
		'runtime' =>[
	          'DEAL' => [
	            'data_type' => '\Bitrix\Crm\DealTable',
	            'reference' => array(
	                '=this.OWNER_ID' => 'ref.ID'
	            ),
	            'join_type' => 'left'
	          ],
	          'CONTACT' => [
	            'data_type' => '\Bitrix\Crm\ContactTable',
	            'reference' => array(
	                '=this.OWNER_ID' => 'ref.ID'
	            ),
	            'join_type' => 'left'
	          ],
	          'COMPANY' => [
	            'data_type' => '\Bitrix\Crm\CompanyTable',
	            'reference' => array(
	                '=this.OWNER_ID' => 'ref.ID'
	            ),
	            'join_type' => 'left'
	          ],
    	]		
])->fetchAll();</pre>